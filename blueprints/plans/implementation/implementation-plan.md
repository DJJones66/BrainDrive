## Requirement Traceability

REQ-001: Create exactly one requested project file at `docs/anvil-fork-pilot-observation.md`.

REQ-002: In that file, explicitly state that it was produced by an isolated Anvil workflow test against `dev` at baseline commit `665cf026f9a60e2981e7f6a36fdea88acb441bd9`.

REQ-003: Describe the purpose as validating Anvil's isolated, stakeholder-gated workflow and unmerged result-branch delivery against the disposable BrainDrive fork.

REQ-004: State that the result remains on an unmerged test branch and that this work includes no pull request or merge.

REQ-005: Include runtime verification commands from `builds/typescript`, in order: `npm ci`, `npm run lint`, `npm test`, `npm run build`.

REQ-006: Include web-client verification commands from `builds/typescript/client_web`, in order: `npm ci`, `npm run lint`, `npm run typecheck`, `npm test`, `npm run build`.

REQ-007: Include MCP verification commands from `builds/mcp_release`, in order: `npm ci`, `npm test`, `npm run build`.

REQ-008: Do not modify runtime behavior, dependencies, lockfiles, configuration, installers, security policy, release files, credentials, existing documentation, or any existing project file.

REQ-009: Avoid any claim that provider text grants validation, workflow, publication, or operational authority.

REQ-010: Permit standard `blueprints/` handoff artifacts only as non-product handoff artifacts; do not treat them as requested project changes.

REQ-011: Encode exactly the 12 commands from REQ-005 through REQ-007 in the structured verification `## Commands` manifest, mark every command required, preserve working directories and order, and set each timeout to 1,200 seconds.

REQ-012: Before every project command in the verification manifest, bind direct `node --version` and `npm --version` probes requiring Node `>=22,<23` and npm `>=10,<11`.

## Architecture

The implementation is documentation-only. The requested project surface is a single new Markdown file under `docs/`, with no edits to existing repository files. This satisfies the bounded pilot goal while preserving runtime, dependency, configuration, installer, release, and security behavior unchanged.

The observation file should use a concise structure:

1. Baseline: identify `dev` and commit `665cf026f9a60e2981e7f6a36fdea88acb441bd9`.
2. Purpose: state the isolated Anvil fork workflow test objective.
3. Branch status: state that the result remains on an unmerged test branch, with no pull request or merge included.
4. Maintainer verification: list the exact runtime, web-client, and MCP command matrix with working directories and order.

Rationale: a single Markdown observation provides the maintainers with reviewable evidence without changing executable behavior or existing documentation. The command matrix belongs in the observation because the specification recommends exact commands and the acceptance criteria require them.

## Milestones

1. Confirm candidate scope before editing.
   Evidence: only `docs/anvil-fork-pilot-observation.md` is authorized as the requested project change; `blueprints/` artifacts may exist only as handoff artifacts.

2. Create `docs/anvil-fork-pilot-observation.md`.
   Requirements covered: REQ-001, REQ-002, REQ-003, REQ-004, REQ-005, REQ-006, REQ-007, REQ-009.

3. Ensure the observation text is bounded and authority-safe.
   Requirements covered: REQ-008, REQ-009.
   Decision evidence: the file must describe Anvil's test output and maintainer verification steps only; it must not claim provider text authorizes validation, publication, operation, merge, or deployment.

4. Produce the structured verification manifest and handoff evidence.
   Requirements covered: REQ-010, REQ-011, REQ-012.

5. Publish only a non-force `anvil-test/*` branch.
   Acceptance evidence: no protected ref, pull request, merge, tag, release, deployment, or deletion is authorized.

## Verification

Verification must run at the exact candidate commit derived from baseline `665cf026f9a60e2981e7f6a36fdea88acb441bd9` plus the authorized documentation-only change.

Before each project command, run direct probes:

```bash
node --version
npm --version
```

The probes must satisfy Node `>=22,<23` and npm `>=10,<11` before that command is accepted.

## Commands

1. Required, timeout 1,200 seconds, working directory `builds/typescript`: `npm ci`
2. Required, timeout 1,200 seconds, working directory `builds/typescript`: `npm run lint`
3. Required, timeout 1,200 seconds, working directory `builds/typescript`: `npm test`
4. Required, timeout 1,200 seconds, working directory `builds/typescript`: `npm run build`
5. Required, timeout 1,200 seconds, working directory `builds/typescript/client_web`: `npm ci`
6. Required, timeout 1,200 seconds, working directory `builds/typescript/client_web`: `npm run lint`
7. Required, timeout 1,200 seconds, working directory `builds/typescript/client_web`: `npm run typecheck`
8. Required, timeout 1,200 seconds, working directory `builds/typescript/client_web`: `npm test`
9. Required, timeout 1,200 seconds, working directory `builds/typescript/client_web`: `npm run build`
10. Required, timeout 1,200 seconds, working directory `builds/mcp_release`: `npm ci`
11. Required, timeout 1,200 seconds, working directory `builds/mcp_release`: `npm test`
12. Required, timeout 1,200 seconds, working directory `builds/mcp_release`: `npm run build`