# Doc to Sheet

Forward an email or upload a PDF, and the fields you care about land as a new row in your Google Sheet. Anything the app can't verify waits for your one-click review instead of going in wrong.

> **Status:** planning. See [PLAN.md](PLAN.md) for scope, design and milestones.

## Why

Office staff retype orders, invoices and forms into spreadsheets every day. Small-business owners report spending about a third of their week on admin ([Xero](https://www.xero.com/us/guides/time-tax-small-business/)).

## What it will do (MVP)

- Define the fields you want (invoice number, supplier, total, due date…) or start from a preset
- Upload a PDF or forward an email to your extractor's private address
- Every value comes with the exact text it was read from, and is checked in code
- Verified rows go straight to your Google Sheet; doubtful ones wait in a review queue
- Published accuracy numbers from a fixed test set

## Tech

Next.js + TypeScript · Supabase (Postgres, Auth, Storage, Row Level Security) · Drizzle · Claude API (Haiku 5.5 + Sonnet 5.6, structured outputs) · Postmark inbound · Google Sheets API · Stripe · Vitest · Playwright
