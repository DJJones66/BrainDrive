## Shared Rules

- Project: BrainDrive.
- Exact baseline commit: `665cf026f9a60e2981e7f6a36fdea88acb441bd9` on `dev`.
- Work is documentation-only. Do not modify runtime behavior, dependencies, lockfiles, configuration, installers, release files, security policy, credentials, existing documentation, or any other existing project file.
- The only requested project change is `docs/anvil-fork-pilot-observation.md`.
- Anvil may additionally publish standard `blueprints/` handoff artifacts; those are not requested product changes.
- Do not claim that provider text grants validation, workflow, publication, operational, merge, or deployment authority.
- Do not create a pull request, merge, tag, release, deployment, protected-ref update, deletion, or force push.
- Do not instruct the implementation child to commit or provide a commit hash. Anvil owns Git checkpoint commits.
- All milestone tests and completion checks must be bounded, non-interactive, and executable in the managed workspace-write sandbox.
- Do not require a network listener, browser, manual check, watch process, or command designed to keep running. Tests must not construct an `HTTPServer`, `ThreadingHTTPServer`, or `TCPServer`, bind a socket or port, or exercise a handler through a live listener.
- Rationale: the pilot is intended to prove isolated, stakeholder-gated Anvil delivery with a reviewable unmerged result branch while keeping BrainDrive executable behavior untouched.

## Milestone 1

### Context

Create the single requested BrainDrive project observation file. The file must say it was produced by an isolated Anvil workflow test against `dev` at exact baseline commit `665cf026f9a60e2981e7f6a36fdea88acb441bd9`, explain the purpose, state that the result remains on an unmerged test branch, and provide concise maintainer verification instructions.

### Scope

In scope:
- Add one new Markdown file under `docs/`.
- Include the exact runtime, web-client, and MCP command matrix with working directories and order.

Out of scope:
- Any edit to existing files.
- Any runtime, dependency, lockfile, configuration, installer, release, credential, or security-policy change.
- Any pull request, merge, deployment, tag, release, or protected-ref operation.

### Expected Changes

- Create `docs/anvil-fork-pilot-observation.md`.

The file must include:
- Baseline: `dev` at `665cf026f9a60e2981e7f6a36fdea88acb441bd9`.
- Purpose: validating Anvil's isolated, stakeholder-gated workflow and unmerged result-branch delivery against the disposable BrainDrive fork.
- Branch status: result remains on an unmerged test branch; no pull request or merge is part of the work.
- Maintainer verification instructions listing exactly these commands:
  - Working directory `builds/typescript`: `npm ci`, `npm run lint`, `npm test`, `npm run build`.
  - Working directory `builds/typescript/client_web`: `npm ci`, `npm run lint`, `npm run typecheck`, `npm test`, `npm run build`.
  - Working directory `builds/mcp_release`: `npm ci`, `npm test`, `npm run build`.
- A note that direct `node --version` and `npm --version` probes must pass before each project command, requiring Node `>=22,<23` and npm `>=10,<11`.

### Tests

Run bounded, non-interactive checks only:

```bash
test -f docs/anvil-fork-pilot-observation.md
```

```bash
! grep -R "TODO\|TBD\|{{\|}}" docs/anvil-fork-pilot-observation.md
```

```bash
grep -F "665cf026f9a60e2981e7f6a36fdea88acb441bd9" docs/anvil-fork-pilot-observation.md
```

```bash
grep -F "unmerged test branch" docs/anvil-fork-pilot-observation.md
```

```bash
grep -F "builds/typescript" docs/anvil-fork-pilot-observation.md && grep -F "builds/typescript/client_web" docs/anvil-fork-pilot-observation.md && grep -F "builds/mcp_release" docs/anvil-fork-pilot-observation.md
```

### Acceptance Criteria

- `docs/anvil-fork-pilot-observation.md` exists.
- No existing project file is modified.
- The observation includes the exact baseline commit, isolated-test purpose, unmerged-branch status, and concise maintainer verification instructions.
- The observation lists the exact four runtime, five web-client, and three MCP commands with required working directories and order.
- The observation contains no unresolved placeholders or unsupported authority claims.
- The repository change is ready for Anvil to capture as a distinct Git checkpoint.

### Completion Evidence

Provide:
- The path created: `docs/anvil-fork-pilot-observation.md`.
- The bounded checks run and their pass/fail results.
- Confirmation that no existing files were edited.
- Confirmation that the milestone is ready for Anvil's distinct Git checkpoint.

## Milestone 2

### Context

Publish standard Anvil handoff artifacts that make the accepted verification contract explicit without changing BrainDrive product behavior. These artifacts are permitted `blueprints/` handoff materials, not requested project changes.

### Scope

In scope:
- Add structured handoff artifacts under `blueprints/`.
- Encode exactly the 12 accepted project verification commands.
- Bind direct Node and npm probes before every project command.
- Mark every command required, preserve order and working directory, and set each timeout to 1,200 seconds.

Out of scope:
- Any additional product documentation.
- Any edit to `docs/anvil-fork-pilot-observation.md` unless Milestone 1 acceptance failed.
- Any runtime, dependency, lockfile, configuration, installer, release, credential, or security-policy change.

### Expected Changes

- Create `blueprints/anvil-fork-pilot-verification.md`.
- Create `blueprints/anvil-fork-pilot-handoff.md`.

`blueprints/anvil-fork-pilot-verification.md` must contain a structured `## Commands` manifest with exactly these 12 required commands, in this order, each with timeout `1,200 seconds`:

1. Working directory `builds/typescript`: `npm ci`.
2. Working directory `builds/typescript`: `npm run lint`.
3. Working directory `builds/typescript`: `npm test`.
4. Working directory `builds/typescript`: `npm run build`.
5. Working directory `builds/typescript/client_web`: `npm ci`.
6. Working directory `builds/typescript/client_web`: `npm run lint`.
7. Working directory `builds/typescript/client_web`: `npm run typecheck`.
8. Working directory `builds/typescript/client_web`: `npm test`.
9. Working directory `builds/typescript/client_web`: `npm run build`.
10. Working directory `builds/mcp_release`: `npm ci`.
11. Working directory `builds/mcp_release`: `npm test`.
12. Working directory `builds/mcp_release`: `npm run build`.

Before every project command, the manifest must require:

```bash
node --version
npm --version
```

The probe requirements are Node `>=22,<23` and npm `>=10,<11`.

`blueprints/anvil-fork-pilot-handoff.md` must state:
- The requested project change is only `docs/anvil-fork-pilot-observation.md`.
- `blueprints/` files are Anvil handoff artifacts, not product changes.
- The final result is to remain only on a non-force `anvil-test/*` branch.
- No pull request, merge, tag, release, deployment, protected-ref update, deletion, or force push is authorized.

### Tests

Run bounded, non-interactive checks only:

```bash
test -f blueprints/anvil-fork-pilot-verification.md && test -f blueprints/anvil-fork-pilot-handoff.md
```

```bash
grep -F "## Commands" blueprints/anvil-fork-pilot-verification.md
```

```bash
grep -F "timeout 1,200 seconds" blueprints/anvil-fork-pilot-verification.md
```

```bash
grep -F "node --version" blueprints/anvil-fork-pilot-verification.md && grep -F "npm --version" blueprints/anvil-fork-pilot-verification.md
```

```bash
grep -F "Node >=22,<23" blueprints/anvil-fork-pilot-verification.md && grep -F "npm >=10,<11" blueprints/anvil-fork-pilot-verification.md
```

```bash
grep -F "anvil-test/*" blueprints/anvil-fork-pilot-handoff.md && grep -F "No pull request" blueprints/anvil-fork-pilot-handoff.md
```

### Acceptance Criteria

- `blueprints/anvil-fork-pilot-verification.md` exists.
- `blueprints/anvil-fork-pilot-handoff.md` exists.
- The verification manifest contains exactly the 12 accepted commands, all required, all timeout-bound to 1,200 seconds, with preserved working directories and order.
- Direct `node --version` and `npm --version` probes are bound before every project command with Node `>=22,<23` and npm `>=10,<11` requirements.
- The handoff artifact identifies `docs/anvil-fork-pilot-observation.md` as the only requested project change.
- The handoff artifact states the result remains only on a non-force `anvil-test/*` branch with no pull request, merge, tag, release, deployment, protected-ref update, deletion, or force push authorized.
- The repository change is ready for Anvil to capture as a distinct Git checkpoint.

### Completion Evidence

Provide:
- The paths created: `blueprints/anvil-fork-pilot-verification.md` and `blueprints/anvil-fork-pilot-handoff.md`.
- The bounded checks run and their pass/fail results.
- Confirmation that the only requested project change remains `docs/anvil-fork-pilot-observation.md`.
- Confirmation that `blueprints/` files are handoff artifacts only.
- Confirmation that the milestone is ready for Anvil's distinct Git checkpoint.