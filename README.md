# iot-system (VOS ERP shell)

## System context

- **What it is:** The ERP front end that coordinates Directus CMS metadata and the Spring Boot API.
- **Owns:** authentication middleware, the subsystem registry UI, tier gating, and the PDF layout designer.
- **Does not own:** the operations of any subsystem (access, CCTV, solar, fleet, telemetry).
- **Runtime:** Next.js app at this root on port 3000.
- **Repository:** `vertextechcorpofficial-create/iot-system` (public; `master` is protected).
- **Depends on:** Directus and the Spring Boot API.
- **Status:** active.

## Layout

- `src/app/` ? routes and API handlers.
- `src/modules/[subsystem]/[module]/` ? four-layer domain modules.
- `src/components/ui/` ? shared primitives.
- `.agent/workflows/` ? architecture rules.

## Run and validate

```powershell
npm run lint
npm run typecheck
npm run dev   # user-started only
```

`master` is protected: push a feature branch and open a PR.

