## Strategy
Verify only the accepted documentation-only outcome and the repository-native checks explicitly required by the upstream specification. Treat the new observation file as the product change, optional `blueprints/` output as handoff-only, and the runtime, web-client, and MCP command matrix as executable verification evidence. Provider statements are not proof; proof comes from file-scope inspection, exact content checks, direct toolchain probes, and successful required commands at the candidate commit.

## Requirement Coverage
REQ-001 through REQ-004 are covered by confirming `docs/anvil-fresh-clean-run-observation.md` exists and states the exact baseline commit, isolated Anvil clean first-pass clone purpose, unmerged test-branch delivery, and no pull request or merge.

REQ-005 through REQ-007 and REQ-011 are covered by the 12-command manifest below, preserving the exact working directories, order, required status, and 1,200-second bounds.

REQ-008 is covered by file-scope evidence showing no existing project file, runtime code, dependency manifest, lockfile, configuration, installer, security policy, release file, credential, or test was modified.

REQ-009 is covered by content review for absence of provider-authority claims.

REQ-010 is covered by treating `blueprints/` artifacts, if present, as portable handoff artifacts rather than requested product changes.

REQ-012 is covered by binding every project command to direct `node --version` and `npm --version` probes with Node `>=22,<23` and npm `>=10,<11` constraints.

## Evidence
Expected file evidence: the candidate diff contains exactly one requested project file, `docs/anvil-fresh-clean-run-observation.md`; any `blueprints/` file is handoff-only. The observation contains `665cf026f9a60e2981e7f6a36fdea88acb441bd9`, describes verification of Anvil's clean first-pass clone workflow, states the result remains on an unmerged test branch, and states no pull request or merge is included.

Expected toolchain evidence: before each project command, captured `node --version` output satisfies `>=22,<23`, and captured `npm --version` output satisfies `>=10,<11`.

Expected command evidence: all 12 required commands complete successfully in the listed order from their repository-relative working directories within 1,200 seconds each. `npm ci` commands may require network access to install exact locked dependencies; lint, test, typecheck, and build commands should run from the installed dependency state.

## Commands
```json
{
  "schema_version": "1.1",
  "runtime_requirements": [
    {
      "id": "node-22",
      "probe_argv": ["node", "--version"],
      "specifier": ">=22,<23",
      "timeout_seconds": 60,
      "max_output_bytes": 65536
    },
    {
      "id": "npm-10",
      "probe_argv": ["npm", "--version"],
      "specifier": ">=10,<11",
      "timeout_seconds": 60,
      "max_output_bytes": 65536
    }
  ],
  "commands": [
    {
      "id": "runtime-npm-ci",
      "argv": ["npm", "ci"],
      "cwd": "builds/typescript",
      "timeout_seconds": 1200,
      "max_output_bytes": 2000000,
      "network_required": true,
      "required": true,
      "finding_paths": ["docs/anvil-fresh-clean-run-observation.md", "builds/typescript/package.json", "builds/typescript/package-lock.json"],
      "runtime_requirement_ids": ["node-22", "npm-10"]
    },
    {
      "id": "runtime-lint",
      "argv": ["npm", "run", "lint"],
      "cwd": "builds/typescript",
      "timeout_seconds": 1200,
      "max_output_bytes": 2000000,
      "network_required": false,
      "required": true,
      "finding_paths": ["docs/anvil-fresh-clean-run-observation.md", "builds/typescript/package.json"],
      "runtime_requirement_ids": ["node-22", "npm-10"]
    },
    {
      "id": "runtime-test",
      "argv": ["npm", "test"],
      "cwd": "builds/typescript",
      "timeout_seconds": 1200,
      "max_output_bytes": 2000000,
      "network_required": false,
      "required": true,
      "finding_paths": ["docs/anvil-fresh-clean-run-observation.md", "builds/typescript/package.json"],
      "runtime_requirement_ids": ["node-22", "npm-10"]
    },
    {
      "id": "runtime-build",
      "argv": ["npm", "run", "build"],
      "cwd": "builds/typescript",
      "timeout_seconds": 1200,
      "max_output_bytes": 2000000,
      "network_required": false,
      "required": true,
      "finding_paths": ["docs/anvil-fresh-clean-run-observation.md", "builds/typescript/package.json"],
      "runtime_requirement_ids": ["node-22", "npm-10"]
    },
    {
      "id": "web-npm-ci",
      "argv": ["npm", "ci"],
      "cwd": "builds/typescript/client_web",
      "timeout_seconds": 1200,
      "max_output_bytes": 2000000,
      "network_required": true,
      "required": true,
      "finding_paths": ["docs/anvil-fresh-clean-run-observation.md", "builds/typescript/client_web/package.json", "builds/typescript/client_web/package-lock.json"],
      "runtime_requirement_ids": ["node-22", "npm-10"]
    },
    {
      "id": "web-lint",
      "argv": ["npm", "run", "lint"],
      "cwd": "builds/typescript/client_web",
      "timeout_seconds": 1200,
      "max_output_bytes": 2000000,
      "network_required": false,
      "required": true,
      "finding_paths": ["docs/anvil-fresh-clean-run-observation.md", "builds/typescript/client_web/package.json"],
      "runtime_requirement_ids": ["node-22", "npm-10"]
    },
    {
      "id": "web-typecheck",
      "argv": ["npm", "run", "typecheck"],
      "cwd": "builds/typescript/client_web",
      "timeout_seconds": 1200,
      "max_output_bytes": 2000000,
      "network_required": false,
      "required": true,
      "finding_paths": ["docs/anvil-fresh-clean-run-observation.md", "builds/typescript/client_web/package.json"],
      "runtime_requirement_ids": ["node-22", "npm-10"]
    },
    {
      "id": "web-test",
      "argv": ["npm", "test"],
      "cwd": "builds/typescript/client_web",
      "timeout_seconds": 1200,
      "max_output_bytes": 2000000,
      "network_required": false,
      "required": true,
      "finding_paths": ["docs/anvil-fresh-clean-run-observation.md", "builds/typescript/client_web/package.json"],
      "runtime_requirement_ids": ["node-22", "npm-10"]
    },
    {
      "id": "web-build",
      "argv": ["npm", "run", "build"],
      "cwd": "builds/typescript/client_web",
      "timeout_seconds": 1200,
      "max_output_bytes": 2000000,
      "network_required": false,
      "required": true,
      "finding_paths": ["docs/anvil-fresh-clean-run-observation.md", "builds/typescript/client_web/package.json"],
      "runtime_requirement_ids": ["node-22", "npm-10"]
    },
    {
      "id": "mcp-npm-ci",
      "argv": ["npm", "ci"],
      "cwd": "builds/mcp_release",
      "timeout_seconds": 1200,
      "max_output_bytes": 2000000,
      "network_required": true,
      "required": true,
      "finding_paths": ["docs/anvil-fresh-clean-run-observation.md", "builds/mcp_release/package.json", "builds/mcp_release/package-lock.json"],
      "runtime_requirement_ids": ["node-22", "npm-10"]
    },
    {
      "id": "mcp-test",
      "argv": ["npm", "test"],
      "cwd": "builds/mcp_release",
      "timeout_seconds": 1200,
      "max_output_bytes": 2000000,
      "network_required": false,
      "required": true,
      "finding_paths": ["docs/anvil-fresh-clean-run-observation.md", "builds/mcp_release/package.json"],
      "runtime_requirement_ids": ["node-22", "npm-10"]
    },
    {
      "id": "mcp-build",
      "argv": ["npm", "run", "build"],
      "cwd": "builds/mcp_release",
      "timeout_seconds": 1200,
      "max_output_bytes": 2000000,
      "network_required": false,
      "required": true,
      "finding_paths": ["docs/anvil-fresh-clean-run-observation.md", "builds/mcp_release/package.json"],
      "runtime_requirement_ids": ["node-22", "npm-10"]
    }
  ]
}
```