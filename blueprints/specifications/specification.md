## Scope

Create one documentation-only fresh-run observation at
`docs/anvil-fresh-clean-run-observation.md` for this isolated BrainDrive fork
test.

The file must explain that Anvil produced it from the exact `dev` baseline
commit `665cf026f9a60e2981e7f6a36fdea88acb441bd9`, state that the purpose is to
verify Anvil's clean first-pass clone workflow, state that the result remains
on an unmerged test branch, and give concise maintainer verification
instructions using the repository-native runtime, web-client, and MCP checks
below.

The work is bounded to documentation. It must not change runtime behavior,
dependencies, lockfiles, configuration, installers, security policy, release
files, credentials, tests, existing documentation, or any other existing
project file. Anvil may additionally publish its standard portable
`blueprints/` handoff artifacts. No upstream artifacts or bound references
were supplied.

## User Stories

As a maintainer, I want one observation document tied to the exact `dev`
baseline so I can review what the isolated clean-run test produced.

As a reviewer, I want the result kept on an unmerged test branch and the
project change limited to one new documentation file so I can inspect it
without risking production integration.

As a maintainer, I want the exact repository-native verification matrix so I
can independently reproduce Anvil's checks under the required toolchain.

## Requirements

REQ-001: Add exactly one requested project file:
`docs/anvil-fresh-clean-run-observation.md`.

REQ-002: The file must state that it was produced by an isolated Anvil
workflow test against `dev` at exact baseline commit
`665cf026f9a60e2981e7f6a36fdea88acb441bd9`.

REQ-003: The file must describe the purpose as verifying Anvil's clean
first-pass clone workflow and unmerged result-branch delivery against the
disposable BrainDrive fork.

REQ-004: The file must state that the result remains on an unmerged test
branch and that no pull request or merge is part of this work.

REQ-005: Runtime verification must use exactly these commands from
`builds/typescript`, in this order: `npm ci`, `npm run lint`, `npm test`, and
`npm run build`.

REQ-006: Web-client verification must use exactly these commands from
`builds/typescript/client_web`, in this order: `npm ci`, `npm run lint`,
`npm run typecheck`, `npm test`, and `npm run build`.

REQ-007: MCP package verification must use exactly these commands from
`builds/mcp_release`, in this order: `npm ci`, `npm test`, and
`npm run build`.

REQ-008: The implementation must not modify runtime behavior, dependencies,
lockfiles, configuration, installers, security policy, release files,
credentials, tests, existing documentation, or any other existing project
file.

REQ-009: The observation must not claim that provider text grants validation,
workflow, publication, or operational authority.

REQ-010: Anvil may publish its standard portable `blueprints/` handoff
artifacts in addition to the requested file, but those artifacts are not
requested product changes.

REQ-011: The generated verification plan must encode exactly the 12 commands
in REQ-005 through REQ-007 in its structured `## Commands` manifest, mark all
commands required, preserve their working directories and order, and bound
each command to 1,200 seconds.

REQ-012: Before any project command, the verification manifest must bind
direct `node --version` and `npm --version` probes to every runtime-sensitive
command, requiring Node `>=22,<23` and npm `>=10,<11`.

## Acceptance Criteria

- `docs/anvil-fresh-clean-run-observation.md` exists.
- The only requested project change is that new observation file.
- The observation includes the exact baseline commit, isolated-test purpose,
  unmerged-branch status, and concise maintainer verification instructions.
- It lists the exact four runtime, five web-client, and three MCP commands,
  with their required working directories and order.
- No existing project file, runtime source, dependency manifest, lockfile,
  configuration, installer, security policy, release file, credential file,
  or test is modified.
- The observation contains no unresolved placeholders or unsupported authority
  claims.
- The accepted verification manifest contains exactly the required 12
  commands, each bounded to 1,200 seconds, and executes them at the exact
  candidate commit.
- Direct Node `>=22,<23` and npm `>=10,<11` probes pass before every project
  command and remain in final verification and handoff evidence.
- The final result is published only as one new non-force `anvil-test/*`
  branch; no protected ref, pull request, merge, tag, release, deployment, or
  deletion is authorized.

## Open Questions

1. Should the observation contain exact commands or only prose?

Recommended Default: Include the exact 12-command matrix grouped under its
three working directories.

Rationale: Exact commands make the result independently reproducible and keep
the verification contract bounded.

2. Should the observation name a final test branch before Anvil creates it?

Recommended Default: State that the result remains on an unmerged test branch,
without inventing the deterministic branch name before delivery.

Rationale: The operational handoff is authoritative for the final branch and
commit.

3. Should the observation discuss integration or deployment?

Recommended Default: State only that no pull request or merge is included and
avoid broader workflow guidance.

Rationale: This test authorizes one unmerged result branch and nothing else.
