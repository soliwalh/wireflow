<!-- BEGIN:nextjs-agent-rules -->
# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
<!-- END:nextjs-agent-rules -->

## Goal

wireflow.co — the Wireflow wireframe/user-flow tool (Next.js landing page plus the
`/app` editor), published via this project. Deployed site subdomain is
`wireflow-rebuild`; custom domain `wireflow.co` points at the production deploy.

## Stack

Next.js 16 (App Router, Turbopack) on Cloudflare Workers via OpenNext
(`open-next.config.ts`), Tailwind v4, React Flow for the editor, Vitest for unit
tests, Playwright for e2e. TypeScript is checked with `tsc --noEmit`.

## Commands

- `npm run dev` — dev server on :3000
- `npm test` — vitest unit suite
- `npm run typecheck` — `tsc --noEmit`
- `npm run lint` — eslint
- `npm run build` — `next build` plus the service-worker build (`scripts/build-sw.mjs`)
- `npx playwright test` — e2e (needs the app running)

## Constraints

- Analytics and the Content-Security-Policy are coupled. `lib/env.ts` owns
  `DEFAULT_RYBBIT` (this site's Rybbit property, `https://rybbit-d367d4.automatio.run`,
  site id 3) and `rybbitScript(env)`. Both `app/layout.tsx` (the script tag) and
  `lib/security.ts` (`script-src` and `connect-src`) read it, so the page can never
  load a beacon its own policy blocks. Change the Rybbit origin in ONE place there.
  A deployment that sets `NEXT_PUBLIC_RYBBIT_SRC` + `NEXT_PUBLIC_RYBBIT_SITE_ID`
  still overrides the default, and the CSP follows it.
- `lib/security.ts` builds the CSP without nonces on purpose: pages are prerendered,
  and it allows only `'self'`, `'unsafe-inline'`, the Rybbit origin, and whatever a
  deployment explicitly enables (GA4, Cloudflare Web Analytics). Widening a
  directive beyond that needs a real reason.
- The landing page must never 500 because an upstream is down: remote data goes
  through `lib/remote-data.ts` `unavailable()`, which logs and returns a fallback
  (no star count, empty sponsor tiers) instead of throwing.
- `next.config.ts` is loaded at server start, so a CSP/header change is not visible
  until the dev server restarts.

## Don't-do

- Don't add a `data-api-key` to the deployed Rybbit tag. Rybbit's ingest key is for
  localhost tracking only; the production tag relies on the page's Origin instead.
- Don't point the tag at a different Rybbit host without updating `DEFAULT_RYBBIT`
  — the CSP will block the script and `/api/track` will never fire.

<!-- BEGIN SYNEXIA-LDD-INVARIANT-1 -->
## Log-Driven Scaffolding Development (LDD)

Use LDD for code, tests and documentation in every project. Respect stricter local contracts, privacy, licensing and release rules.

1. Start from a chat prompt, TODO, issue or FAQ. Record its identity, pinned source, expected result, acceptance checks and unknowns.
2. Inventory the repository, project, module, package, file, class, method, behavioral atoms and imports. Resolve each caller, callee and dependency. Describe what the method does, how and why, inputs, outputs, side effects, exceptions, cost and examples.
3. Scaffold only missing behavior in an isolated candidate. Delegate to a verified reference or fail explicitly. Never replace working code with a stub. Log bounded, redacted entry, return, failure and unresolved work on each step down and up. Preserve ordering, state, lifetimes and public behavior.
4. Use MOP, M3 and CPULLM on CPU. Keep exact evidence and mandatory checks separate from summaries. Give an LLM only the unresolved task and context it needs. Verify its proposal independently.
5. Implement one cohesive atom per pass. Use tested, repeatable recipes for recurring patterns. Verify the diff, lint, compilation, tests and runtime. Record failed, held, uncovered and unrun checks explicitly.
6. Recheck affected callers, tests and documentation. Return from method to class, file, package, module, project and repository, then verify downstream consumers. A blocked dependency or missing required gate keeps the parent open.
7. Deposit authorized source, documentation, tests, redacted logs and receipts. Record the next unresolved TODO. Repeat this review for the LDD tools themselves. Logs establish observed events only.
<!-- END SYNEXIA-LDD-INVARIANT-1 -->

<!-- M3-DCD-LDD-1:2026-12-26 -->
## Donor-first review for this fork

Apply M3-DCD-1, FAQDD and SYNEXIA-LDD-1 to all modules, including bug fixes, documentation, proposals and enhancements. Preserve upstream guidance, attribution and stricter local rules. Record the source, license, behavior and tests of existing implementations. Reuse, compose, bridge or adapt them before writing code for a remaining gap.

Connect each FAQ to a contract, example and regression check. Attach imports to files and track method use separately. Reproduce bugs with bounded test-only debug probes, check the first divergence against a counterexample, and remove probes before delivery. Run deterministic M3/MOP passes and Luhn summaries before bounded CpuLLM review. Keep every mandatory diagnostic. Build each change in dependency order, run independent checks in parallel where appropriate and reconcile results serially. Record unrun checks as NOT_RUN. Keep private evidence in authorized GitHub and Drive locations.
<!-- /M3-DCD-LDD-1:2026-12-26 -->
