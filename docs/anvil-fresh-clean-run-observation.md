# Anvil Fresh Clean Run Observation

Anvil produced this observation from an isolated workflow test against `dev` at baseline commit `665cf026f9a60e2981e7f6a36fdea88acb441bd9`.

The purpose of this isolated pilot is verifying Anvil's clean first-pass clone workflow and unmerged result-branch delivery against the disposable BrainDrive fork. The result remains on an unmerged test branch. No pull request or merge is part of this work.

## Maintainer Verification

Run the following command matrix in order from a clean checkout of the result branch. Before every project command, run direct `node --version` and `npm --version` probes and confirm Node `>=22,<23` and npm `>=10,<11`.

### Runtime

Working directory: `builds/typescript`

1. `npm ci`
2. `npm run lint`
3. `npm test`
4. `npm run build`

### Web Client

Working directory: `builds/typescript/client_web`

1. `npm ci`
2. `npm run lint`
3. `npm run typecheck`
4. `npm test`
5. `npm run build`

### MCP Release

Working directory: `builds/mcp_release`

1. `npm ci`
2. `npm test`
3. `npm run build`
