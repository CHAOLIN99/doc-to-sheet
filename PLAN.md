# Doc to Sheet — Build Plan

*Project #4 in a portfolio series, after [subscription-tracker](https://github.com/CHAOLIN99/subscription-tracker), [invoice-followup](https://github.com/CHAOLIN99/invoice-followup) and [no-show-reducer](https://github.com/CHAOLIN99/no-show-reducer). Plan written 2026-12-21. Product name: TBD (see §12).*

## 1. Goal

A web app for **office admins and small teams** who retype orders, invoices and forms into spreadsheets by hand. Forward an email or upload a PDF; the app pulls out the fields you defined and adds a row to your Google Sheet, after you've checked anything it isn't sure about.

**Why this one:** small-business owners report spending about a third of their week on admin ([Xero](https://www.xero.com/us/guides/time-tax-small-business/)), much of it moving data between documents and spreadsheets.

**Success for the MVP:** a user defines an "extractor" (the fields they want) in two minutes, forwards a document, and a correct row appears in their sheet. Rows the app can't verify wait for a one-click review instead of going in wrong.

**Portfolio goal:** **applied AI that is measured**, not a chatbot wrapper: schema-constrained extraction, code that checks the model's answers, a human review step, and a published accuracy score on a test set.

---

## 2. Key decisions

| Decision | Choice | Why |
|---|---|---|
| Framework | **Next.js (App Router) + TypeScript strict** | Same as #2 and #3. |
| Database, login, files | **Supabase** (Postgres, Auth, Storage, RLS) + Drizzle | Same setup as #2 and #3; Storage holds uploaded files. |
| AI model | **Claude Haiku 5.5** (`claude-haiku-5-5`) by default; retry once with **Claude Sonnet 5.6** (`claude-sonnet-5-6`) when checks fail | Haiku is built for high-volume extraction and is cheap; Sonnet only for the hard cases. |
| Getting JSON back | Claude **structured outputs** (a JSON schema built from the user's extractor) | The response always matches the schema, so parsing never breaks. |
| PDFs | Sent to Claude as PDF document blocks | Claude reads both the text and the layout (tables, scanned pages). |
| Forwarded email | **Postmark inbound** webhook, one private address per extractor | Mature inbound parsing with attachments. |
| Spreadsheet | **Google Sheets API** with the `drive.file` scope + Google Picker; CSV download as a fallback | `drive.file` only touches sheets the user picks or the app creates, and it's a non-sensitive scope, so Google's app review is much lighter. |
| Background work | A `jobs` table + Supabase Cron every minute | Email webhooks must answer fast; extraction can take several seconds. |
| Billing | Stripe Checkout + Customer Portal | Same as #2 and #3. |
| Tests | Vitest, Playwright, plus an **eval script** on a fixed test set | Normal tests check the code; the eval checks the AI's accuracy. |

**Not in the MVP:** Excel/OneDrive or Airtable output, line-item tables split into many rows, Zapier integration, handwriting, team accounts.

---

## 3. How extraction works

1. A document arrives (upload or forwarded email). Store it in Supabase Storage and add a `jobs` row.
2. The worker turns the user's extractor into a JSON schema. Every field comes back as `{ value, evidence }`, where `evidence` is the exact text the value was read from. (Claude's citations feature can't be combined with structured outputs, so the schema asks for the quote instead.)
3. Call Haiku 5.5 with the document and the schema. The document is **data only**: the system prompt says to ignore any instructions inside it, and the model has no tools, so a malicious document can at worst produce wrong values.
4. **Check every field in code:**
   - The value has the right type (a real date, a number, a known currency).
   - The `evidence` text actually appears in the document's text (for PDFs with a text layer).
   - Cross-checks the user turned on, for example `subtotal + tax = total`.
5. All checks pass → append the row to the sheet. Any check fails → retry once with Sonnet 5.6. Still failing → the row goes to the **Review** queue with the doubtful fields highlighted.
6. Record the model, tokens, cost, check results and timing for every job.

---

## 4. Data model (Postgres)

```ts
users       { id, email, plan, stripeCustomerId?, monthlyDocLimit }
extractors  { id, userId, name, fields: { key, label, type: 'text' | 'number' | 'date' | 'money' | 'email', required }[],
              checks: { kind: 'sum', parts: string[], total: string }[], inboundAddress UNIQUE, sheetId?, sheetTab? }
documents   { id, userId, extractorId, source: 'upload' | 'email', storagePath, fromEmail?, receivedAt, deleteAfter }
jobs        { id, userId, documentId, status: 'queued' | 'running' | 'done' | 'review' | 'failed',
              claimedAt?, attempts, model?, inputTokens?, outputTokens?, costMicros? }
extractions { id, userId, documentId, values: jsonb, checks: jsonb, status: 'appended' | 'review' | 'rejected', appendedAt?, sheetRowRef? }
googleTokens{ userId PRIMARY KEY, refreshTokenEncrypted, scope }
```

**Rules:** every table has a `userId` and RLS, with user requests run as `ROLE authenticated` (same as #2). A job is claimed with `UPDATE … WHERE status = 'queued'` so two workers can't process one document. Originals are deleted after 30 days by default.

---

## 5. Measuring accuracy (the portfolio centrepiece)

- A test set of **50 documents** in `evals/` (invoices, purchase orders, receipts), each with a hand-checked answer file. All are **synthetic or public samples**: no real customer data in this public repo.
- `pnpm eval` runs every document through the real pipeline and reports: field accuracy, how many rows were auto-appended vs sent to review, **wrong values that passed the checks** (the number that matters most), and cost per document.
- Results go in `docs/evals.md` with the date, model and prompt version. Any change to the prompt, the schema builder or the model runs the eval first and records the result.
- The eval calls the paid API, so it runs locally, not in CI.

---

## 6. Security and privacy

- Documents often hold financial and personal data. Keep originals 30 days (configurable), never log document contents, and let users delete everything.
- Inbound email: verify the Postmark webhook's credentials, accept only known extractor addresses, limit attachment size and types (PDF, PNG, JPG), and optionally only accept senders on the user's allow-list.
- Google refresh tokens are encrypted at rest. The app asks only for `drive.file`.
- Per-user monthly document caps stop a runaway bill.
- Check the Claude API's data-use terms and say plainly in the privacy policy what is sent to it.

---

## 7. Screens

1. **Extractors:** list; create from a preset (invoice, purchase order, receipt) or from scratch; field editor; cross-checks; connect a Google Sheet.
2. **Try it:** upload a sample and see the extracted fields with their evidence highlighted, before going live.
3. **Inbox:** every document with its status (appended, needs review, failed).
4. **Review:** the document on one side, fields on the other, doubtful fields highlighted; approve, edit or reject.
5. **Settings:** usage this month, retention, billing, delete account.
6. **Public:** landing page with the published accuracy numbers, pricing, privacy policy.

---

## 8. Project structure and rules

```
doc-to-sheet/
├── app/ (marketing), (app), api/jobs/worker, api/webhooks/{postmark,stripe}, api/google/callback
├── src/extraction/   buildSchema(), extract(), checkFields(): the only code that calls Claude
├── src/sheets/       appendRow(): the only Google Sheets code
├── src/jobs/         claimJob(), runWorker()
├── src/db/
├── evals/            sample documents + expected answers + runner
└── e2e/
```

**Rules for AGENTS.md:** only `src/extraction` calls the model; always structured outputs; nothing goes into a sheet unless every check passed or a human approved it; document text is untrusted data; model, prompt or schema changes need an eval run.

---

## 9. Milestones

### Weekend 0: setup (≈3 h)
- [ ] Next.js + Supabase + Drizzle + Vercel; agent setup (AGENTS.md, `pnpm verify` with knip and jscpd)
- [ ] Anthropic API key with a monthly spend limit; Google Cloud project; Postmark account

### Weekend 1: extraction core (≈12 h)
- [ ] Extractor editor and `buildSchema()`
- [ ] Upload → `extract()` with Haiku → `checkFields()` → result screen with evidence
- [ ] 20 test documents + answer files + `pnpm eval` (first accuracy number)

### Weekend 2: pipeline (≈12 h)
- [ ] Jobs table + worker + Sonnet retry; Review screen
- [ ] Google sign-in for Sheets (`drive.file` + Picker), `appendRow()`, CSV download
- [ ] Postmark inbound webhook and per-extractor addresses

### Weekend 3: accuracy (≈10 h)
- [ ] Grow the test set to 50; tune the prompt and checks; record results in `docs/evals.md`
- [ ] Usage caps, cost tracking, retention cleanup job

### Weekend 4: launch (≈10 h)
- [ ] Stripe billing (free: 20 documents/month; Pro: $29/month for 500)
- [ ] Landing page with accuracy numbers, privacy policy, Google OAuth consent screen
- [ ] README case study with the eval table and a 60-second demo video

### Later
Line items as multiple rows, Excel/Airtable output, Zapier, team accounts, handwritten documents.

---

## 10. MVP is done when

- [ ] Upload or forward → correct row in the user's Google Sheet, end to end
- [ ] Nothing reaches a sheet without passing every check or a human approval
- [ ] `pnpm eval` reports field accuracy ≥ 95% on 50 documents, with "wrong but passed checks" under 1% (targets to confirm after weekend 1)
- [ ] One user can never see another's documents (tested)
- [ ] Monthly caps and cost tracking work

---

## 11. Portfolio payoff

- **Résumé line:** "Built an AI document-to-spreadsheet pipeline (Next.js, Claude structured outputs, Google Sheets API) that checks every extracted field in code against the source text and routes doubtful rows to human review; X% field accuracy on a 50-document test set at $Y per document." (Fill in real numbers only.)
- **Interview stories:** why "wrong but confident" is the metric that matters, evidence quotes instead of citations, prompt injection from documents, choosing a cheaper model and retrying with a stronger one, `drive.file` instead of full Sheets access.

---

## 12. Open questions

1. Product name and domain (also needed for the inbound email address).
2. Pricing: $29/month for 500 documents, with 20 free?
3. Accuracy targets in §10: confirm after the first eval run.
4. Postmark inbound, or another inbound-email provider?
