# node-bun-lock ⚠️

Minimal **Express** server with a committed **`bun.lockb`** — an **unsupported**
binary lockfile for this platform.

- `server.js` calls `app.listen(process.env.PORT || 3000)`.
- `start` script: `node server.js`.
- Lockfile: `bun.lockb` (Bun, binary). **Not honored by the platform.**

## Expected on deploy
**`bun.lockb` → UNSUPPORTED → falls back to `npm install` (non-deterministic) →
`DZNODE002` WARNING.** The platform cannot read Bun's binary lockfile, so it
ignores it and runs a plain `npm install`, resolving dependency ranges fresh. The
resulting tree is non-deterministic. Expected outcome is a **DZNODE002 WARNING**,
not a hard failure. The app still installs/runs via npm — the warning flags the
lost determinism.
