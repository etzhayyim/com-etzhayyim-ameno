# actor-ameno

`kotoba-lang/actor-ameno` is the on-demand, browser-local WASM execution actor
for Kotoba models and content-addressed actor components. It owns resolution,
integrity verification, local inference, and bounded execution; it does not own
the user-facing Ameno application, which remains `kotoba-lang/ameno`.

Historical repository: `etzhayyim/com-etzhayyim-ameno` (GitHub redirect).
The published package name `@etzhayyim/ameno` remains a compatibility identity.

Tamaki may schedule or observe an Ameno run, but Ameno cannot mutate Tamaki's
world model, extend its lease, or perform external effects without the normal
capability and governor boundaries.

## Verification

```bash
npm ci
npm run typecheck
npm test
```
