---
name: guvenlik-kontrolu
description: Applies a 14-point security check to web, mobile and API projects (authorization, IDOR, API keys, prices, input validation, webhooks, coupons, roles, login codes, prompt injection, XSS, file uploads, .env, SQL/NoSQL injection). Use when creating an app, or when writing or changing backend, API, login, payment, form, upload, database, WebSocket or AI bot code, even if the user does not mention security. Also use for requests such as "is this secure", "security check", "audit this project", "ready to deploy?", "güvenli mi", "güvenlik kontrolü yap" or "yayına hazır mı". Do not use for changes that only affect styling, copy or animation.
---

# Security check

Core principle: trust nothing that comes from the client. A user can change every part of a request, so the server decides permissions, prices and validity.

Write the report and any questions in the user's language.

## The 14 checks

Critical checks are marked **C**.

1. **C** Admin: every page and API endpoint checks permission on the server.
2. **C** Record ids: reading, changing and deleting a record all verify that the user may access it.
3. **C** API keys: secret keys exist only on the backend, with no fallback value in the code.
4. **C** Prices: the server calculates prices and totals.
5. Input: the server validates types and limits (negative, zero, huge).
6. **C** Webhooks: signatures are verified and each event is processed once.
7. Coupons: checking and redeeming happen in one atomic operation.
8. **C** Roles: never taken from the request, always assigned by the server.
9. Login: passwords and codes have an attempt limit per account and a temporary lockout.
10. AI bots: output is untrusted, and tools run with the current user's permissions.
11. XSS: user content is escaped on output, and user-supplied links allow only `https:` or `http:`.
12. Uploads: the type is detected from the content, and files are stored off the main domain.
13. **C** `.env`: listed in `.gitignore`, and any leaked key is revoked and replaced.
14. **C** Queries: SQL is parameterized, and NoSQL filters accept only expected types.

For the reasoning, code examples or test steps behind a check, read its entry in [references/checklist.md](references/checklist.md).

## What to do

### When writing or changing code

1. Identify the checks the work touches. Do not add features the project does not have just to satisfy the list.
2. Build the protection together with the feature, using the project's existing libraries and patterns.
3. Verify the relevant checks in the code before finishing. If the project has tests, add one for the case that must be rejected (for example, another user's record returns `403` or `404`).
4. If you notice a flaw in code you were not asked to touch, report it instead of fixing it. The user may not expect changes outside the request.

### When auditing an existing project

1. List the entry points first: API endpoints, server actions, WebSocket and other realtime events, webhooks, forms, uploads, database queries and access rules. Include less obvious ones such as batch, compare, comment and reaction endpoints. Protection is often missing there while the main endpoints are fine.
2. Compare all 14 checks with every entry point. One safe endpoint says nothing about the others.
3. Where it is cheap and safe, confirm a suspected flaw by running the code locally with test data. State which findings were confirmed this way and which come from reading the code.
4. Deliver the report. Do not change the code unless the user asked for fixes.

## Report

Cover all 14 checks in an audit, and only the relevant ones when writing code. List flaws first, most serious first:

| # | Check | Status | Evidence | Recommendation |
|---|---|---|---|---|
| 2 | Record ids | Flaw | `api/orders.ts:42` | Add a `user_id` condition to the query |

Status is one of: **Safe**, **Flaw**, **Not applicable**, **Could not verify**.

- Say "Safe" only if you saw the protection in the code, and cite the line. If you could not see it, for example because the setting lives in a dashboard, say "Could not verify" and name what to look at. A false "safe" does more harm than not checking.
- Judge severity by real impact in this project. A critical check can have a minor flaw, and the reverse.
- Never call a project "completely secure". The list does not cover topics such as CSRF, vulnerable dependencies and password storage. Mention obvious problems there separately.

## Care

- If you find a secret, give its location but never its value, because reports and chat logs can leak too. Recommend revoking and replacing it.
- Try attacks only in the user's local or test environment. On a live system they can damage real data, so ask first.
