## Fixtures

- Baseline fixture: `dev` at `665cf026f9a60e2981e7f6a36fdea88acb441bd9`.
  Rationale: ties the observation to the exact upstream clean first-pass clone baseline.

- Requested project fixture: `docs/anvil-fresh-clean-run-observation.md` as the only requested project change.
  Rationale: verifies the documentation-only scope without touching runtime code, dependencies, configuration, CI, tests, installers, security policy, release files, credentials, lockfiles, or existing documentation.

- Optional handoff fixture: `blueprints/anvil-fresh-clean-run-verification.md` may exist only as portable handoff output, not as a requested product change.
  Rationale: allowed by the upstream package while preserving product scope.

- Toolchain fixture: direct `node --version` and `npm --version` probes before every project command, requiring Node `>=22,<23` and npm `>=10,<11`.
  Rationale: prevents runtime-sensitive verification from relying on unstated local toolchain assumptions.

## Scenarios

1. Clean observation creation
   - Given the exact baseline commit `665cf026f9a60e2981e7f6a36fdea88acb441bd9`
   - When the isolated Anvil workflow adds the observation file
   - Then `docs/anvil-fresh-clean-run-observation.md` exists and states that the pilot verifies Anvil's clean first-pass clone workflow.

2. Delivery boundary preservation
   - Given the result is an isolated disposable BrainDrive fork test
   - When the observation is reviewed
   - Then it states the result remains on an unmerged test branch and that no pull request or merge is part of this work.

3. Scope containment
   - Given the change is documentation-only
   - When file-scope evidence is inspected
   - Then the only requested project change is `docs/anvil-fresh-clean-run-observation.md`, with optional `blueprints/` output treated as handoff-only.

4. Authority boundary
   - Given provider text is not operational proof
   - When the observation is reviewed
   - Then it contains no claim that provider text grants validation, workflow, publication, operational authority, production readiness, merge approval, or deployment authority.

5. Repository-native verification
   - Given the candidate commit contains the observation
   - When the required command matrix runs in order
   - Then all 12 commands complete with successful Node and npm probes immediately before each command.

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

## Expected Evidence

- `docs/anvil-fresh-clean-run-observation.md` exists.
- The observation contains `665cf026f9a60e2981e7f6a36fdea88acb441bd9`.
- The observation states it was produced by an isolated Anvil workflow test against `dev`.
- The observation states the purpose is to verify Anvil's clean first-pass clone workflow and unmerged result-branch delivery against the disposable BrainDrive fork.
- The observation states the result remains on an unmerged test branch.
- The observation states no pull request or merge is part of this work.
- The observation lists the exact runtime, web-client, and MCP commands with working directories and order.
- File-scope evidence shows no existing project files modified.
- Any `blueprints/` file is identified as portable handoff output, not a requested product change.
- Verification evidence shows all 12 commands ran in order, each bounded to 1,200 seconds.
- Verification evidence shows direct Node `>=22,<23` and npm `>=10,<11` probes passed before every project command.
- Publication evidence, if applicable, is limited to one new non-force `anvil-test/*` branch, with no pull request, merge, protected ref update, tag, release, deployment, deletion, or force push.

## Regression Coverage

- Scope regression: ensures no runtime code, dependency manifest, lockfile, configuration, CI, test, installer, security policy, release file, credential, or existing documentation file is changed.
- Baseline regression: ensures the observation remains tied to exact commit `665cf026f9a60e2981e7f6a36fdea88acb441bd9` rather than a vague branch state.
- Workflow regression: ensures the document describes only the isolated clean first-pass clone pilot and does not imply production integration.
- Delivery regression: ensures the result remains documented as an unmerged test branch with no pull request or merge included.
- Verification regression: ensures maintainers can reproduce the repository-native runtime, web-client, and MCP checks using the exact 12-command matrix.
- Toolchain regression: ensures each runtime-sensitive command is preceded by explicit Node and npm version probes.
- Authority regression: ensures the observation does not claim provider text grants validation, workflow, publication, or operational authority.