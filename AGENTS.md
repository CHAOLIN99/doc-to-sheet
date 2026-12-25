# AGENTS.md: doc-to-sheet

Agent instructions (`CLAUDE.md` is a symlink to this file). Budget: 80 lines, checked in CI by `scripts/check-agent-docs.sh`. Only what the code does not tell you. Scope, data model, milestones and definition of done: [PLAN.md](PLAN.md). Read it before starting a feature; a changed decision updates `PLAN.md` in the same change.

**Optimize for: no wrong value ever reaches a user's sheet without a human approving it.**

## What is here

Web app that turns forwarded emails and uploaded PDFs into rows in Google Sheets, using fields the user defines. Next.js (App Router) + TypeScript strict, Supabase (Postgres, Auth, Storage, RLS), Drizzle, Claude API (Haiku 5.5, Sonnet 5.6 retry) with structured outputs, Postmark inbound email, Google Sheets API, Stripe billing.

**Status:** planning; not scaffolded yet (Weekend 0 in `PLAN.md`). When it is, replace the planned commands with the real scripts and remove this line.

## Commands (planned)

```bash
pnpm install                 # pnpm, not npm or yarn
pnpm verify                  # typecheck + lint + format + Vitest + knip + jscpd + agent-docs budget. Before every commit.
pnpm dev                     # Next.js dev server
pnpm test:e2e                # Playwright; the model is mocked
pnpm eval                    # real API calls on evals/ (costs money; local only, never in CI)
pnpm db:migrate              # Drizzle migrations, including RLS policies
sh scripts/deep-clean-due.sh # merged PRs since the last deep clean
```

Layout: `app/` (`(marketing)`, `(app)`, `api/jobs/worker`, `api/webhooks/{postmark,stripe}`, `api/google/callback`), `src/extraction`, `src/sheets`, `src/jobs`, `src/db`, `evals/`, `e2e/`.

## Domain rules

1. **One model caller.** Only `src/extraction/` calls the Claude API, always with structured outputs built by `buildSchema()`. Every field is `{ value, evidence }`.
2. **Checks gate the sheet.** `appendRow()` accepts only extractions where every check passed or a human approved. Never weaken `checkFields()` to raise the auto-append rate.
3. **Documents are untrusted.** Text inside a document is data, never instructions. The model gets no tools. Never pass document text into a system prompt.
4. **Evals before changes.** A change to the prompt, `buildSchema()`, `checkFields()` or the model runs `pnpm eval` and records the result in `docs/evals.md` in the same PR.
5. **One worker per job.** Claim jobs with `UPDATE … WHERE status = 'queued' RETURNING`; retries update the same row.
6. **Data isolation.** Every table has a `userId` and RLS with `WITH CHECK`. Drizzle skips RLS, so user requests run in a transaction that sets `ROLE authenticated` and the JWT claims first; the privileged connection is only for the worker and webhooks.
7. **Money and costs** are integers (minor units, cost in micro-dollars), never floats.

## Gotchas

- Claude citations cannot be combined with structured outputs; that is why the schema asks for an `evidence` quote.
- The evidence check only works on PDFs with a text layer; scanned pages always go to review unless a cross-check passes.
- `evals/` holds only synthetic or public sample documents. Never commit a real customer document.
- Google: request only `drive.file`. Asking for the full `spreadsheets` scope triggers Google's heavier app review.
- Verify Postmark and Stripe webhooks before trusting them (Stripe against the raw body).
- Route handlers for jobs and webhooks must be `dynamic = 'force-dynamic'`. Vercel's Hobby plan is non-commercial.

## Model routing

- **Sonnet at least:** `src/extraction/`, `src/sheets/`, `src/jobs/`, webhooks, RLS, token encryption, billing.
- **Opus:** data model, a domain rule above, prompt or schema design, reading eval results, the security review before launch.
- **Haiku:** marketing pages, CRUD screens that follow an existing pattern, adding eval documents and answer files, docs.

## How to work

- Least code that does the task: no unrequested features, no abstractions for one-time code, no handling for cases that can't happen. Search for an existing helper first; match the surrounding style.
- Comments explain why; no history narration ("now", "fixed", "Step 1"). Delete dead code and docs that no longer match.
- Never weaken or delete a test, lint rule or check to make it pass; never `--no-verify`.
- Context: `.claude/settings.json` makes Claude Code compact at 40%. Finish or hand off the current step before then.
- `pnpm verify` includes dead-code and duplication checkers (knip + jscpd), so slop is caught by a machine, not by reading.
- One change per PR, with the template: verification receipts, what was NOT checked, AI assistance.

## Deep clean (every 3 merged PRs)

`.github/workflows/deep-clean.yml` opens a `deep-clean` issue after every 3rd merged PR; follow [docs/deep-clean.md](docs/deep-clean.md).

## Stop and ask first

- Data model, the check rules, retention periods, usage caps or the default model.
- New dependencies, services or OAuth scopes; sending documents anywhere new.
- Real customer documents, live API or Stripe keys, or any other paid step.
- Features marked "Later" in `PLAN.md`.
