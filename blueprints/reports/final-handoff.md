# Blueprint handoff

## Outcome

BrainDrive was implemented and verified before this portable Blueprint snapshot was published.

## Run and test

No independently verified run command was registered for this change. Re-run only the exact registered verification commands below, in order. First confirm the accepted runtime requirements:

- `node-22`: `node --version` must satisfy `>=22,<23`
- `npm-10`: `npm --version` must satisfy `>=10,<11`

Then run:

```console
# runtime-npm-ci (cwd: builds/typescript)
cd builds/typescript
npm ci

# runtime-lint (cwd: builds/typescript)
cd builds/typescript
npm run lint

# runtime-test (cwd: builds/typescript)
cd builds/typescript
npm test

# runtime-build (cwd: builds/typescript)
cd builds/typescript
npm run build

# web-npm-ci (cwd: builds/typescript/client_web)
cd builds/typescript/client_web
npm ci

# web-lint (cwd: builds/typescript/client_web)
cd builds/typescript/client_web
npm run lint

# web-typecheck (cwd: builds/typescript/client_web)
cd builds/typescript/client_web
npm run typecheck

# web-test (cwd: builds/typescript/client_web)
cd builds/typescript/client_web
npm test

# web-build (cwd: builds/typescript/client_web)
cd builds/typescript/client_web
npm run build

# mcp-npm-ci (cwd: builds/mcp_release)
cd builds/mcp_release
npm ci

# mcp-test (cwd: builds/mcp_release)
cd builds/mcp_release
npm test

# mcp-build (cwd: builds/mcp_release)
cd builds/mcp_release
npm run build
```

## Result

- Anvil result branch: `anvil-test/braindrive-fork-pilot-request-add-one-documentation-only-pilot-f4a8b2710e`
- Verified pre-Blueprint input commit: `ff6708b5f2d9c932bd388c4a8906cbd046a38121`
- Published project knowledge: `blueprints/`

## Known limits

This immutable snapshot is created before the Blueprint commit can be assigned. Remote delivery occurs only after final verification, so this file does not assert the final combined commit or the current remote delivery outcome. Use `anvil handoff` for that authoritative operational result.
