# Anvil Fork Pilot Observation

This observation was produced by an isolated Anvil workflow test against `dev` at exact baseline commit `665cf026f9a60e2981e7f6a36fdea88acb441bd9`.

## Purpose

The purpose is validating Anvil's isolated, stakeholder-gated workflow and unmerged result-branch delivery against the disposable BrainDrive fork.

## Branch Status

The result remains on an unmerged test branch. No pull request or merge is part of this work.

## Maintainer Verification

Before each project command, run direct version probes in the same working directory:

```bash
node --version
npm --version
```

The probes must pass and show Node `>=22,<23` and npm `>=10,<11`.

Run the following command matrix in order.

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
