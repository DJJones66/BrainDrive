## Strategy
Produce requirement-level verification for the documentation-only fork pilot at the exact candidate commit derived from baseline `665cf026f9a60e2981e7f6a36fdea88acb441bd9` plus the authorized new observation file. The strategy is limited to the accepted repository-native checks: runtime, web-client, and MCP package commands. Provider text is not treated as proof; evidence must come from command execution and file inspection at the candidate commit.

Direct `node --version` and `npm --version` probes are required before each runtime-sensitive command. The bound toolchain is Node `>=22,<23` and npm `>=10,<11`. The `npm ci` commands may require network access to resolve package artifacts; all other commands are expected to run from installed dependencies.

## Requirement Coverage
REQ-001 through REQ-004 are covered by checking that `docs/anvil-fork-pilot-observation.md` exists and by maintainer review of its required content.

REQ-005 through REQ-007 and REQ-011 are covered by the exact 12-command manifest below, preserving working directories, order, required status, and 1,200 second bounds.

REQ-008 through REQ-010 are covered by scope evidence: only the new observation file is a requested project change, while any `blueprints/` files are handoff artifacts only.

REQ-012 is covered by binding every project command to direct Node and npm version probes with PEP 440 constraints.

## Evidence
Expected evidence is command exit status `0`, bounded logs showing the invoked command completed, and version probe output satisfying Node `>=22,<23` and npm `>=10,<11` before each project command.

File-scope evidence should show `docs/anvil-fork-pilot-observation.md` as the only requested project file change, with any `blueprints/` files classified as non-product handoff artifacts. Runtime, dependency, lockfile, configuration, installer, release, credential, security-policy, and existing documentation files must show no requested modification.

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
      "max_output_bytes": 65536
    },
    {
      "id": "npm-10",
      "probe_argv": ["npm", "--version"],
      "specifier": ">=10,<11",
      "timeout_seconds": 30,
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
      "finding_paths": ["builds/typescript/package.json", "builds/typescript/package-lock.json"],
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
      "finding_paths": ["builds/typescript"],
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
      "finding_paths": ["builds/typescript"],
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
      "finding_paths": ["builds/typescript"],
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
      "finding_paths": ["builds/typescript/client_web/package.json", "builds/typescript/client_web/package-lock.json"],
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
      "finding_paths": ["builds/typescript/client_web"],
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
      "finding_paths": ["builds/typescript/client_web"],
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
      "finding_paths": ["builds/typescript/client_web"],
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
      "finding_paths": ["builds/typescript/client_web"],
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
      "finding_paths": ["builds/mcp_release/package.json", "builds/mcp_release/package-lock.json"],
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
      "finding_paths": ["builds/mcp_release"],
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
      "finding_paths": ["builds/mcp_release"],
      "runtime_requirement_ids": ["node-22", "npm-10"]
    }
  ]
}
```