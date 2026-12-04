# AGENTS.md — iot-system (VOS ERP shell)

The Next.js 16 front end that coordinates **Directus CMS** (subsystem registry, menu
trees, company profile, subscription tiers) and the **Spring Boot API**
(authentication, permissions, business operations).

| Item | Value |
| --- | --- |
| Remote | `https://github.com/vertextechcorpofficial-create/iot-system` |
| Default branch | `master` (a legacy `main` also exists; do not push there) |
| Port | `3000` (`npm run dev`) |
| Platform guides | [`..\README.md`](../README.md), [`..\CO_DEVELOPER_GUIDE.md`](../CO_DEVELOPER_GUIDE.md), [`..\SUBSYSTEM_ACCESS_GUIDE.md`](../SUBSYSTEM_ACCESS_GUIDE.md) |

## Critical rule: server execution

> [!CAUTION]
> **NEVER START THE SERVER AUTOMATICALLY.**
>
> - Do **not** run `npm run dev`, `npm start`, `next dev`, or any background daemon
>   unless the user explicitly asks in that turn.
> - Do not restart or stop a running server as a side effect of editing.
> - Verify statically only:
>   ```powershell
>   npm run lint
>   npm run typecheck
>   npm run build   # allowed; non-daemon, heavy
>   ```

## Next.js version warning

This Next.js has breaking changes. Read `node_modules/next/dist/docs/` before using an
API, and heed deprecation notices; do not assume the framework you know.

## Module architecture

Every module lives in `src/modules/[subsystem]/[module-name]/` and follows the
4-layer order `types → services → api → hooks → components`. The full standard is in
[`.agent/workflows/architecture-rules.md`](.agent/workflows/architecture-rules.md) and
[`.agent/workflows/create-new-module.md`](.agent/workflows/create-new-module.md).

Strict invariants:

1. `services/` is pure TypeScript — no React, JSX, or UI imports.
2. `components/` never calls `fetch()` or Directus directly; data arrives via hooks.
3. Zod schemas in `types/` are the single source of truth for payloads.
4. Imports use the `@/...` alias; never relative `../../`.

## Auth and access — do not weaken

- `src/middleware.ts` is the gatekeeper: JWT in `vos_access_token`, `role: "ADMIN"`
  bypasses subsystem and module checks, and company tier gates locked modules.
- The developer bypasses (`NEXT_PUBLIC_AUTH_DISABLED`, `NEXT_PUBLIC_LOCKED_MODULE_MODE`,
  mock cookies) are **local-only conveniences**. Never enable them in a deployed
  environment, never treat them as a security control, and never document them as one.
- Never log, return, or expose tokens, and never add a route that skips the
  middleware check.

## Secrets

- Real values live in `.env.local` (git-ignored); `.env.example` stays value-free.
- Never commit `DIRECTUS_STATIC_TOKEN`, Spring credentials, or API keys in source,
  fixtures, or docs.

## Commit and push

Commit with a detailed semantic message and push after every change. **`master` is
protected**: direct pushes are rejected with GH013 ("Changes must be made through a
pull request"; the required check is "Lint + Typecheck + Build"). Push a feature
branch and open a PR per [`..\GIT_WORKFLOW_GUIDE.md`](../GIT_WORKFLOW_GUIDE.md);
never force-push `master`. A change is not done until the PR is open and the local
branch is pushed.


## Local network exposure and sign-in

Every system must be reachable from the local network once it is running, and every
system must require a sign-in for every request.

- Bind to the LAN interface (`HOST=0.0.0.0` or the machine's LAN address), not
  loopback-only. Document the port and the URL operators use.
- LAN exposure is not public exposure: never port-forward, tunnel, or publish a system
  to the internet without TLS and an access gate in front of it.
- Authentication is enforced server-side on every route and API, including `/` and
  `/health`. The sign-in route and the static assets needed to render the sign-in page
  are the only unauthenticated responses.
- There are no anonymous display modes. An unattended screen (signage, wall display,
  kiosk) signs in with its own session and keeps that session; it is not made public to
  avoid the login.
- Bootstrap credential, and only when no logins are present: `iot` / `iot`, one shared
  operator account per system. Provision it only to a system that has no working login
  yet, so a fresh install has a first way in. If any login already exists - a dashboard
  account, users in the database, NVR credentials, or credentials already in `.env` -
  do not add, reset, or overwrite `iot` / `iot`; leave the existing logins untouched.
  It lives in the system's untracked `.env`, never in tracked source, never in a client
  bundle, never in a log line.
- When provisioned, `iot` / `iot` is a bootstrap credential, not a permanent one: do not
  weaken hashing, session handling, rate limiting, or constant-time comparison to
  accommodate it.
- Sign-in issues an `HttpOnly`, `SameSite` session cookie (`Secure` when TLS terminates
  here), rate-limits failures, and compares secrets in constant time.
- Migration path: when a system gains real account storage, move users and roles into its
  database - `iot_`-prefixed tables in the existing IoT database - and retire the shared
  bootstrap credential. The rule itself does not change: LAN-open, sign-in on everything.

## Deployment bundle & environment files

- `.env.example` is the tracked contract template. A broad `.env*` ignore must negate
  it (`!.env.example`) wherever the template is tracked; live `.env` / `.env.local`
  and live state databases stay untracked.
- **Private containers only:** one deliberate migration archive may be tracked in
  `deployment-bundle/` as `<system>-deployment-bundle.zip` plus its `MANIFEST.json` and
  `README-DEPLOY.txt`. Refresh it by hand; runtime writes must never flow into it.
- No bundle, live env file, or state data may enter a public remote. The public
  surfaces in this workspace are `vertextechcorpofficial-create/iot-system`,
  `vertextechcorpofficial-create/employee-relations`, and DSM's `system/` mirror
  `Xerman09/Men2-Vertex-SolarMonitoring`.
- A bundle must stay out of a publicly mirrored subtree.
- Bundles exclude `node_modules`, `.next`, caches, logs, and whole-repository archives.

- Public remote: no env, tokens, or state data. Keep `.env.local` untracked and never add a bundle here.



## Resizable sidebars

Every navigation sidebar, and every persistent side panel that behaves like one, must be
width-resizable on desktop:

- A drag handle sits on the sidebar's inner edge. Width is clamped to a per-system
  minimum and maximum; never below 200 px when expanded.
- The handle is a focusable `role="separator"` with keyboard resizing: `Left`/`Right`
  by 16 px (`Shift` 32 px), `Home`/`End` for the bounds, and double-click to reset.
  This is the non-dragging alternative required by WCAG 2.5.7.
- Persist the width per sidebar in `localStorage` and clamp it when read.
- Disable resizing below the desktop breakpoint; collapsed, icon-rail, off-canvas and
  mobile-dock states keep their existing behaviour.
- Keep keyboard focus visible on the handle and suppress width transitions while
  dragging.


## README and system context

Every system must have a `README.md` at its container root and, when it has one, inside
`system/`. The README is the context document; `AGENTS.md` holds the operating rules.
`AGENTS.md` lives only at the container root. Never add or keep one inside
`system/`: that tree is published as its own repository and inherits the container
rules. A `system/AGENTS.md` duplicates authority and must be deleted.


Each README opens with a `## System context` section covering:

- what the system is, and what it owns and does not own
- the runtime entry point and port
- repository topology (parent, mirror/submodule, branch)
- upstream and downstream dependencies
- current status and known gaps

A missing README, or a README without that section, leaves the system undocumented.


## Deployment bundle layout and sync

A deployment bundle is one zip archive plus its manifest, tracked side by side.

- The archive is `deployment-bundle/<system>-deployment-bundle.zip`, where `<system>` is the system's
  short kebab-case name (for example `access-control`). It contains only the payload
  files, at paths relative to the application's `system/` directory: no top-level
  `system/` folder and no extra nesting.
- Restore by extracting it inside `system/`:
  `Expand-Archive <system>-deployment-bundle.zip -DestinationPath system -Force`.
- `deployment-bundle/MANIFEST.json` sits beside the archive, never inside it. It lists
  every payload `path` relative to `system/` with size and SHA-256, and declares
  `restoreRoot: "system"` and `artifact: "<system>-deployment-bundle.zip"`.
- `deployment-bundle/README-DEPLOY.txt`, and any apply script, also sits beside the
  archive and is never extracted into the application.
- Keep the archive and its manifest in sync with the tree, not with their current file
  list: rebuild both whenever a bundled file under `system/` changes, and when a new
  suitable file is created under `system/` (env, state, config, persistent data). A
  stale pair is a broken restore.
- Bundles contain secrets and state; they belong in private repositories only and never
  in a publicly mirrored subtree.

## Propose before modifying

Before any file change, present the plan and your recommendations to the user and wait
for explicit approval. Do not edit, commit, push, migrate, rewrite history, or delete
anything until the user says go.

- State what you propose to change and why, and name the affected repositories.
- Offer alternatives when the choice is not obvious, with a recommendation.
- Ask for a clear go-ahead; silence, an unanswered question, or a cancelled prompt is
  not approval.
- Read-only inspection (reading files, git status, git log) is always allowed.
- Once approved, execute only what was agreed; if the scope changes, stop and ask again.

## Database changes need explicit permission

Never modify the database without the user's explicit permission in the current
conversation. This covers every store: the central Directus/MySQL instance, local
SQLite files, JSON state files, and stateful config.

A database change includes: creating, altering or dropping collections/tables,
fields, indexes or relations; inserting, updating or deleting rows; seeding,
truncating or restoring a dump; running migrations or schema provisioners;
changing roles or permissions; and rotating credentials held in the database.

- Read-only queries, schema inspection and exporting read results are allowed.
- If a task seems to need a write, stop and present the exact statement(s), the
  target database or collection, the rows affected, and a rollback plan. Then wait.
- Approval is per-change. "Fix the data" is not blanket permission, and approval
  of one write never authorizes another.
## Ergonomic UI

Every interface must be ergonomic on desktop and mobile. Ergonomics is a requirement,
not a polish pass: if a control is hard to reach, read, hit, or recover from, the
interface is not done.

- Put primary actions where the hand already is: the bottom dock / thumb zone on mobile,
  the screen edge or an in-flow panel on desktop. Never make the operator stretch.
- Touch targets are at least 44x44 CSS px on coarse pointers and 24x24 on fine pointers;
  keep at least 8 px between destructive controls.
- Respect safe areas, dynamic viewports (100dvh), and the on-screen keyboard; fixed
  chrome must never cover the focused control.
- One-handed phone use must be possible: frequent actions sit in the bottom 40% of the
  viewport, and drawers dismiss by tap or swipe.
- Text stays readable at a glance: at least 16 px body text on mobile, tabular numerals
  for live values, and the contrast rules in this file.
- Every state is reachable and reversible: loading, empty, error, offline, and an undo
  path for destructive actions. Never trap the operator in a flow.
- Keyboard and pointer parity: every pointer action has a keyboard path, visible focus,
  and no hover-only controls.
- No motion, layout shift, or auto-focus that moves the target while the operator is
  reaching for it.
- Verify at a 360x640 phone viewport and a desktop window before calling the UI done.


## Loading and processing states

Every operation that is not instant must show that it is working, in the place where the
result will appear. This is not about micro-interactions; it is about anything a person
can wait on.

- Show the busy state immediately when the action starts, not after a timeout, and clear
  it on both the success and the failure path.
- Put it in the element that will hold the result (skeleton, placeholder, or spinner plus
  a short label) and reserve the space so the layout does not jump.
- Live media: a camera tile, map layer or stream shows a connecting state until the first
  frame arrives. If that fails or times out it becomes "offline - reconnect", never an
  endless spinner and never a blank tile that looks ready.
- Lists, tables and detail panes show a skeleton while fetching; never show an empty
  state while a request is still running.
- Buttons and forms disable the control while submitting, show progress on it, and
  prevent duplicate submits; re-enable it when the request settles.
- Reconnects, re-syncs, uploads and report generation follow the same rule, including
  their retry and backoff attempts.
- Loading, empty, error and offline are four distinct states; never collapse them.
- Use `aria-busy` and `role="status"` (or an accessible label) so the state is announced,
  and keep it readable without colour alone.
- Never invent fake progress percentages; use an indeterminate indicator unless real
  progress is known.
- Work under roughly 300 ms may skip the indicator; do not flash a spinner for it.
- One component's loading state must not block unrelated parts of the screen.