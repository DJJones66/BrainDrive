## Requirement Traceability

| Requirement | Plan Coverage | Rationale / Evidence |
|---|---|---|
| REQ-001 | Create exactly one requested project file: `docs/anvil-fresh-clean-run-observation.md`. | The requested product change is a single new documentation file. |
| REQ-002 | In that file, state it was produced by an isolated Anvil workflow test against `dev` at baseline commit `665cf026f9a60e2981e7f6a36fdea88acb441bd9`. | The baseline commit is explicit and must be copied verbatim. |
| REQ-003 | Describe the purpose as verifying Anvil's clean first-pass clone workflow and unmerged result-branch delivery against the disposable BrainDrive fork. | This is the central observation the document exists to preserve. |
| REQ-004 | State that the result remains on an unmerged test branch and that no pull request or merge is part of this work. | Prevents implying integration, review workflow, or production adoption. |
| REQ-005 | Include the runtime verification commands from `builds/typescript`, in order: `npm ci`, `npm run lint`, `npm test`, `npm run build`. | Uses the exact repository-native runtime matrix from the specification. |
| REQ-006 | Include the web-client verification commands from `builds/typescript/client_web`, in order: `npm ci`, `npm run lint`, `npm run typecheck`, `npm test`, `npm run build`. | Uses the exact repository-native web-client matrix from the specification. |
| REQ-007 | Include the MCP package verification commands from `builds/mcp_release`, in order: `npm ci`, `npm test`, `npm run build`. | Uses the exact repository-native MCP matrix from the specification. |
| REQ-008 | Do not modify runtime behavior, dependencies, lockfiles, configuration, installers, security policy, release files, credentials, tests, existing documentation, or any other existing project file. | Scope is documentation-only and limited to one new requested file. |
| REQ-009 | Avoid claims that provider text grants validation, workflow, publication, or operational authority. | The document should describe the isolated observation only. |
| REQ-010 | Optionally allow standard portable `blueprints/` handoff artifacts, but do not treat them as requested product changes. | Product scope remains the single new observation file. |
| REQ-011 | The structured verification `## Commands` manifest must contain exactly the 12 project commands, all required, preserving working directories and order, each bounded to 1,200 seconds. | This makes verification reproducible and bounded. |
| REQ-012 | Before every project command, bind direct `node --version` and `npm --version` probes requiring Node `>=22,<23` and npm `>=10,<11`. | Runtime-sensitive commands must verify toolchain versions immediately before execution. |

## Architecture

The implementation is documentation-only. The candidate change consists of one new Markdown observation file at `docs/anvil-fresh-clean-run-observation.md`; no existing project file is edited.

The observation file should be structured as a short maintainer-facing note with these contents:

1. Baseline and origin: isolated Anvil workflow test against `dev` at `665cf026f9a60e2981e7f6a36fdea88acb441bd9`.
2. Purpose: verify Anvil's clean first-pass clone workflow and unmerged result-branch delivery against the disposable BrainDrive fork.
3. Delivery boundary: result remains on an unmerged test branch; no pull request, merge, protected ref update, tag, release, deployment, or deletion is part of the work.
4. Maintainer verification instructions: the exact runtime, web-client, and MCP command matrix with working directories and command order.
5. Authority boundary: no provider text is represented as granting validation, workflow, publication, or operational authority.

Rationale: keeping the observation as a standalone file preserves reviewability, avoids modifying existing documentation, and satisfies the isolated fresh-run goal without touching runtime or operational surfaces.

## Milestones

1. Confirm scope boundary from the specification.
   Evidence: only `docs/anvil-fresh-clean-run-observation.md` is a requested project change; `blueprints/` artifacts are optional handoff artifacts and not product changes.

2. Draft the observation file.
   Include the exact baseline commit, isolated-test purpose, unmerged-branch status, no-PR/no-merge boundary, and concise maintainer verification instructions.

3. Review the observation for unsupported claims.
   Ensure it does not state or imply provider-granted validation, workflow authority, publication authority, operational authority, production readiness, deployment, merge approval, or broader integration status.

4. Verify file-scope compliance.
   Confirm no runtime source, dependency manifest, lockfile, configuration, installer, security policy, release file, credential file, test, or existing documentation file is modified.

5. Execute verification at the exact candidate commit.
   Use the structured command manifest below, preserving command order, working directories, required status, 1,200-second bounds, and Node/npm probes before every project command.

6. Publish only a non-force `anvil-test/*` branch.
   Do not open a pull request, merge, tag, release, deploy, delete refs, or update protected refs.

## Verification

The verification manifest must execute at the exact candidate commit containing the new observation file.

## Commands

| Order | Working Directory | Required Probes Before Command | Required Command | Timeout Seconds | Required |
|---:|---|---|---|---:|---|
| 1 | `builds/typescript` | `node --version` must satisfy `>=22,<23`; `npm --version` must satisfy `>=10,<11` | `npm ci` | 1200 | yes |
| 2 | `builds/typescript` | `node --version` must satisfy `>=22,<23`; `npm --version` must satisfy `>=10,<11` | `npm run lint` | 1200 | yes |
| 3 | `builds/typescript` | `node --version` must satisfy `>=22,<23`; `npm --version` must satisfy `>=10,<11` | `npm test` | 1200 | yes |
| 4 | `builds/typescript` | `node --version` must satisfy `>=22,<23`; `npm --version` must satisfy `>=10,<11` | `npm run build` | 1200 | yes |
| 5 | `builds/typescript/client_web` | `node --version` must satisfy `>=22,<23`; `npm --version` must satisfy `>=10,<11` | `npm ci` | 1200 | yes |
| 6 | `builds/typescript/client_web` | `node --version` must satisfy `>=22,<23`; `npm --version` must satisfy `>=10,<11` | `npm run lint` | 1200 | yes |
| 7 | `builds/typescript/client_web` | `node --version` must satisfy `>=22,<23`; `npm --version` must satisfy `>=10,<11` | `npm run typecheck` | 1200 | yes |
| 8 | `builds/typescript/client_web` | `node --version` must satisfy `>=22,<23`; `npm --version` must satisfy `>=10,<11` | `npm test` | 1200 | yes |
| 9 | `builds/typescript/client_web` | `node --version` must satisfy `>=22,<23`; `npm --version` must satisfy `>=10,<11` | `npm run build` | 1200 | yes |
| 10 | `builds/mcp_release` | `node --version` must satisfy `>=22,<23`; `npm --version` must satisfy `>=10,<11` | `npm ci` | 1200 | yes |
| 11 | `builds/mcp_release` | `node --version` must satisfy `>=22,<23`; `npm --version` must satisfy `>=10,<11` | `npm test` | 1200 | yes |
| 12 | `builds/mcp_release` | `node --version` must satisfy `>=22,<23`; `npm --version` must satisfy `>=10,<11` | `npm run build` | 1200 | yes |

Final evidence should show:

- The only requested project file added is `docs/anvil-fresh-clean-run-observation.md`.
- The observation contains the exact baseline commit `665cf026f9a60e2981e7f6a36fdea88acb441bd9`.
- The observation states the isolated clean first-pass clone workflow purpose.
- The observation states the result remains on an unmerged test branch and no pull request or merge is included.
- The 12 required commands completed in order with successful Node and npm probes before each command.
- Publication, if performed, is limited to one new non-force `anvil-test/*` branch.