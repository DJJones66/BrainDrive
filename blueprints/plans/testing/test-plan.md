## Fixtures

- Baseline fixture: `dev` at commit `665cf026f9a60e2981e7f6a36fdea88acb441bd9`.
  Rationale: anchors the pilot observation to the exact upstream package and prevents review against a drifting branch.

- Requested project file fixture: `docs/anvil-fork-pilot-observation.md`.
  Rationale: this is the only requested BrainDrive project change; it must contain the baseline, isolated-test purpose, unmerged-branch status, and maintainer verification matrix.

- Handoff artifact fixture: optional `blueprints/` artifacts only.
  Rationale: these may publish Anvil verification and handoff evidence, but they are not product changes and must not alter runtime behavior.

- Toolchain fixture: direct `node --version` and `npm --version` probes before every project command, requiring Node `>=22,<23` and npm `>=10,<11`.
  Rationale: every accepted repository-native check is runtime-sensitive and must be tied to the same bounded toolchain evidence.

## Scenarios

1. Documentation-only observation creation
   - Given the exact baseline commit `665cf026f9a60e2981e7f6a36fdea88acb441bd9`
   - When `docs/anvil-fork-pilot-observation.md` is added
   - Then the file states it was produced by an isolated Anvil workflow test against `dev` at that baseline commit.

2. Pilot purpose review
   - Given the observation file
   - When a maintainer reads its purpose section
   - Then it describes validating Anvil's isolated, stakeholder-gated workflow and unmerged result-branch delivery against the disposable BrainDrive fork.

3. Branch and authority boundary review
   - Given the observation file and handoff scope
   - When a reviewer inspects the result
   - Then it states the result remains on an unmerged test branch, with no pull request or merge as part of the work, and it makes no unsupported provider-authority claims.

4. Maintainer verification reproduction
   - Given the observation file
   - When a maintainer follows the command matrix
   - Then the runtime, web-client, and MCP commands are listed with exact working directories and order.

5. Scope regression check
   - Given the candidate change
   - When file scope is inspected
   - Then the only requested project change is `docs/anvil-fork-pilot-observation.md`; optional `blueprints/` files are handoff artifacts only.

## Commands

```json
{
  "schema_version": "1.1",
  "runtime_requirements": [
    {
      "id": "node-22",
      "probe_argv": ["node", "--version"],
      "specifier": ">=22,<23",
      "timeout_seconds": 30,
      "required_before_each_project_command": true
    },
    {
      "id": "npm-10",
      "probe_argv": ["npm", "--version"],
      "specifier": ">=10,<11",
      "timeout_seconds": 30,
      "required_before_each_project_command": true
    }
  ],
  "commands": [
    {
      "order": 1,
      "required": true,
      "cwd": "builds/typescript",
      "argv": ["npm", "ci"],
      "timeout_seconds": 1200,
      "runtime_requirement_ids": ["node-22", "npm-10"]
    },
    {
      "order": 2,
      "required": true,
      "cwd": "builds/typescript",
      "argv": ["npm", "run", "lint"],
      "timeout_seconds": 1200,
      "runtime_requirement_ids": ["node-22", "npm-10"]
    },
    {
      "order": 3,
      "required": true,
      "cwd": "builds/typescript",
      "argv": ["npm", "test"],
      "timeout_seconds": 1200,
      "runtime_requirement_ids": ["node-22", "npm-10"]
    },
    {
      "order": 4,
      "required": true,
      "cwd": "builds/typescript",
      "argv": ["npm", "run", "build"],
      "timeout_seconds": 1200,
      "runtime_requirement_ids": ["node-22", "npm-10"]
    },
    {
      "order": 5,
      "required": true,
      "cwd": "builds/typescript/client_web",
      "argv": ["npm", "ci"],
      "timeout_seconds": 1200,
      "runtime_requirement_ids": ["node-22", "npm-10"]
    },
    {
      "order": 6,
      "required": true,
      "cwd": "builds/typescript/client_web",
      "argv": ["npm", "run", "lint"],
      "timeout_seconds": 1200,
      "runtime_requirement_ids": ["node-22", "npm-10"]
    },
    {
      "order": 7,
      "required": true,
      "cwd": "builds/typescript/client_web",
      "argv": ["npm", "run", "typecheck"],
      "timeout_seconds": 1200,
      "runtime_requirement_ids": ["node-22", "npm-10"]
    },
    {
      "order": 8,
      "required": true,
      "cwd": "builds/typescript/client_web",
      "argv": ["npm", "test"],
      "timeout_seconds": 1200,
      "runtime_requirement_ids": ["node-22", "npm-10"]
    },
    {
      "order": 9,
      "required": true,
      "cwd": "builds/typescript/client_web",
      "argv": ["npm", "run", "build"],
      "timeout_seconds": 1200,
      "runtime_requirement_ids": ["node-22", "npm-10"]
    },
    {
      "order": 10,
      "required": true,
      "cwd": "builds/mcp_release",
      "argv": ["npm", "ci"],
      "timeout_seconds": 1200,
      "runtime_requirement_ids": ["node-22", "npm-10"]
    },
    {
      "order": 11,
      "required": true,
      "cwd": "builds/mcp_release",
      "argv": ["npm", "test"],
      "timeout_seconds": 1200,
      "runtime_requirement_ids": ["node-22", "npm-10"]
    },
    {
      "order": 12,
      "required": true,
      "cwd": "builds/mcp_release",
      "argv": ["npm", "run", "build"],
      "timeout_seconds": 1200,
      "runtime_requirement_ids": ["node-22", "npm-10"]
    }
  ]
}
```

## Expected Evidence

- File evidence: `docs/anvil-fork-pilot-observation.md` exists and includes `665cf026f9a60e2981e7f6a36fdea88acb441bd9`, `dev`, `isolated Anvil workflow test`, and `unmerged test branch`.

- Scope evidence: no existing project file is modified; no runtime source, dependency manifest, lockfile, configuration, installer, release file, security policy, credential, or existing documentation file changes are present.

- Command evidence: each of the 12 project commands exits `0` at the candidate commit, after direct `node --version` and `npm --version` probes that satisfy Node `>=22,<23` and npm `>=10,<11`.

- Handoff evidence: any `blueprints/` files are classified as Anvil handoff artifacts only, and the final result remains on a non-force `anvil-test/*` branch with no pull request, merge, tag, release, deployment, protected-ref update, deletion, or force push.

## Regression Coverage

- REQ-001 through REQ-004: covered by the observation file existence and content checks for baseline, purpose, and unmerged-branch status.

- REQ-005 through REQ-007: covered by the exact runtime, web-client, and MCP command ordering in the command manifest.

- REQ-008: covered by scope inspection proving no existing project files or executable surfaces changed.

- REQ-009: covered by text review confirming the observation does not claim provider text grants validation, workflow, publication, operational, merge, or deployment authority.

- REQ-010: covered by separating optional `blueprints/` handoff artifacts from the single requested product documentation change.

- REQ-011: covered by the structured `## Commands` manifest containing exactly 12 required project commands, each with preserved working directory, order, and `1200` second timeout.

- REQ-012: covered by binding `node --version` and `npm --version` probes to every project command with Node `>=22,<23` and npm `>=10,<11` requirements.