## Shared Rules

Project: BrainDrive.

Baseline: start from `dev` at exact commit `665cf026f9a60e2981e7f6a36fdea88acb441bd9`.

Requested product outcome: add one documentation-only fresh-run observation at `docs/anvil-fresh-clean-run-observation.md` stating that this isolated pilot verifies Anvil's clean first-pass clone workflow.

All milestone tests and completion checks must be bounded, non-interactive, and executable in the managed workspace-write sandbox.

Do not change runtime code, dependencies, lockfiles, configuration, CI, tests, installers, security policy, release files, credentials, or existing documentation. Standard portable `blueprints/` handoff artifacts are allowed, but they are not requested product changes.

Do not require a network listener, browser, manual check, watch process, or command designed to keep running. Milestone tests must not construct an `HTTPServer`, `ThreadingHTTPServer`, or `TCPServer`, bind a socket or port, or exercise a handler through a live listener. Test rendering and handler behavior in memory only; live-listener checks are outside these milestone prompts.

Do not claim that provider text grants validation, workflow, publication, operational authority, production readiness, merge approval, or deployment authority.

Preserve the final delivery boundary: one new non-force `anvil-test/*` branch only; no pull request, merge, protected ref update, tag, release, deployment, ref deletion, or force push is authorized.

Each milestone must leave a distinct repository diff for Anvil checkpointing. Do not run `git commit` or provide a commit hash; Anvil owns checkpoint commits.

Rationale: the scope is intentionally narrow so maintainers can review a clean first-pass clone observation without runtime or operational risk.

## Milestone 1

### Context

Prepare the portable handoff blueprint that records the exact verification contract for the isolated BrainDrive fresh-run observation. This blueprint is allowed output under the specification, but it is not a requested product change.

The blueprint must encode the exact 12 repository-native project commands, in order, with required direct `node --version` and `npm --version` probes before every command. Node must satisfy `>=22,<23`; npm must satisfy `>=10,<11`; every project command must be required and bounded to 1,200 seconds.

### Scope

Only create a portable blueprint under `blueprints/`. Do not create or edit `docs/anvil-fresh-clean-run-observation.md` in this milestone. Do not modify any existing project file.

### Expected Changes

- Create `blueprints/anvil-fresh-clean-run-verification.md`.

### Tests

Run bounded, non-interactive checks that confirm:

1. `blueprints/anvil-fresh-clean-run-verification.md` exists.
2. The blueprint contains a `## Commands` manifest.
3. The manifest contains exactly these 12 required project commands in this exact order:
   1. Working directory `builds/typescript`: `npm ci`
   2. Working directory `builds/typescript`: `npm run lint`
   3. Working directory `builds/typescript`: `npm test`
   4. Working directory `builds/typescript`: `npm run build`
   5. Working directory `builds/typescript/client_web`: `npm ci`
   6. Working directory `builds/typescript/client_web`: `npm run lint`
   7. Working directory `builds/typescript/client_web`: `npm run typecheck`
   8. Working directory `builds/typescript/client_web`: `npm test`
   9. Working directory `builds/typescript/client_web`: `npm run build`
   10. Working directory `builds/mcp_release`: `npm ci`
   11. Working directory `builds/mcp_release`: `npm test`
   12. Working directory `builds/mcp_release`: `npm run build`
4. Every command row states timeout `1200` seconds and required `yes`.
5. Every command row states direct probes before command: `node --version` must satisfy `>=22,<23`; `npm --version` must satisfy `>=10,<11`.
6. No existing repository file is modified.

Do not run the 12 project commands in this milestone unless the implementation environment is already at the final candidate commit. This milestone exists to create the structured manifest and verify its contents.

### Acceptance Criteria

- `blueprints/anvil-fresh-clean-run-verification.md` exists.
- The blueprint has a `## Commands` manifest with exactly the required 12 project commands, required status, working directories, order, probes, and 1,200-second bounds.
- The blueprint states that it is a portable handoff artifact and not a requested product change.
- No runtime, dependency, lockfile, configuration, CI, test, installer, security, release, credential, or existing documentation file is changed.
- No unresolved placeholders appear in the blueprint.

### Completion Evidence

Provide evidence that:

- The only repository change in this milestone is `blueprints/anvil-fresh-clean-run-verification.md`.
- The `## Commands` manifest contains exactly 12 rows for the required commands.
- Node and npm probe requirements are present before every command.
- Each command is marked required and bounded to 1,200 seconds.
- The workspace is ready for Anvil checkpointing without the implementation child creating a commit.

## Milestone 2

### Context

Create the requested BrainDrive observation document. The document must state that Anvil produced it from an isolated workflow test against `dev` at `665cf026f9a60e2981e7f6a36fdea88acb441bd9`, that the purpose is verifying Anvil's clean first-pass clone workflow and unmerged result-branch delivery against the disposable BrainDrive fork, and that the result remains on an unmerged test branch with no pull request or merge included.

The document must include concise maintainer verification instructions using the exact runtime, web-client, and MCP command matrix from the specification.

### Scope

Create only the requested project documentation file. Do not edit existing documentation or any runtime, dependency, configuration, CI, test, installer, security, release, credential, or lockfile path.

### Expected Changes

- Create `docs/anvil-fresh-clean-run-observation.md`.

### Tests

Run bounded, non-interactive checks that confirm:

1. `docs/anvil-fresh-clean-run-observation.md` exists.
2. The observation contains exact baseline commit `665cf026f9a60e2981e7f6a36fdea88acb441bd9`.
3. The observation states the isolated Anvil workflow test purpose.
4. The observation states that the result remains on an unmerged test branch.
5. The observation states that no pull request or merge is part of this work.
6. The observation lists the exact runtime commands from `builds/typescript`, in order: `npm ci`, `npm run lint`, `npm test`, `npm run build`.
7. The observation lists the exact web-client commands from `builds/typescript/client_web`, in order: `npm ci`, `npm run lint`, `npm run typecheck`, `npm test`, `npm run build`.
8. The observation lists the exact MCP commands from `builds/mcp_release`, in order: `npm ci`, `npm test`, `npm run build`.
9. The observation contains no provider-authority claim and no unresolved placeholders.
10. The only requested project file added is `docs/anvil-fresh-clean-run-observation.md`; any `blueprints/` file remains a portable handoff artifact, not a product change.

At the final candidate commit, execute the full required verification sequence in order. Before every project command, run direct `node --version` and `npm --version` probes and confirm Node `>=22,<23` and npm `>=10,<11`.

Project commands to execute:

1. From `builds/typescript`: `npm ci`
2. From `builds/typescript`: `npm run lint`
3. From `builds/typescript`: `npm test`
4. From `builds/typescript`: `npm run build`
5. From `builds/typescript/client_web`: `npm ci`
6. From `builds/typescript/client_web`: `npm run lint`
7. From `builds/typescript/client_web`: `npm run typecheck`
8. From `builds/typescript/client_web`: `npm test`
9. From `builds/typescript/client_web`: `npm run build`
10. From `builds/mcp_release`: `npm ci`
11. From `builds/mcp_release`: `npm test`
12. From `builds/mcp_release`: `npm run build`

Each project command is required and bounded to 1,200 seconds.

### Acceptance Criteria

- `docs/anvil-fresh-clean-run-observation.md` exists.
- The only requested project change is that new observation file.
- The observation includes the exact baseline commit, isolated-test purpose, unmerged-branch status, and concise maintainer verification instructions.
- The observation lists the exact four runtime, five web-client, and three MCP commands with required working directories and order.
- No existing project file, runtime source, dependency manifest, lockfile, configuration, installer, security policy, release file, credential file, or test is modified.
- The observation contains no unresolved placeholders or unsupported authority claims.
- The final verification run executes exactly the required 12 project commands in order at the exact candidate commit, with successful Node and npm probes before each command.
- The result remains eligible for publication only as one new non-force `anvil-test/*` branch; no pull request, merge, protected ref update, tag, release, deployment, deletion, or force push is authorized.

### Completion Evidence

Provide evidence that:

- `docs/anvil-fresh-clean-run-observation.md` is present and contains `665cf026f9a60e2981e7f6a36fdea88acb441bd9`.
- The observation states that this isolated pilot verifies Anvil's clean first-pass clone workflow and unmerged result-branch delivery.
- The observation states that no pull request or merge is part of this work.
- The final file-scope check shows no existing project files modified.
- The final verification evidence includes the 12 required commands in order, their working directories, 1,200-second bounds, and successful direct Node `>=22,<23` plus npm `>=10,<11` probes before every command.
- The workspace is ready for Anvil checkpointing and publication on one non-force `anvil-test/*` branch, without the implementation child creating a commit.