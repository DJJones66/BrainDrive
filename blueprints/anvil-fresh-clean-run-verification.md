# Anvil Fresh Clean Run Verification Blueprint

This is a portable handoff artifact for the isolated BrainDrive fresh-run observation. It records the verification contract only and is not a requested product change.

## Contract

- Execute the commands in the exact order listed in the `## Commands` manifest.
- Before every project command, run direct version probes in the same execution environment:
  - `node --version` must satisfy `>=22,<23`.
  - `npm --version` must satisfy `>=10,<11`.
- Every project command is required.
- Every project command is bounded to `1200` seconds.
- Do not substitute package manager commands, working directories, probes, required status, order, or timeout bounds.

## Commands

| Order | Working directory | Command | Required | Timeout seconds | Direct probes before command |
| --- | --- | --- | --- | --- | --- |
| 1 | `builds/typescript` | `npm ci` | yes | 1200 | `node --version` satisfies `>=22,<23`; `npm --version` satisfies `>=10,<11` |
| 2 | `builds/typescript` | `npm run lint` | yes | 1200 | `node --version` satisfies `>=22,<23`; `npm --version` satisfies `>=10,<11` |
| 3 | `builds/typescript` | `npm test` | yes | 1200 | `node --version` satisfies `>=22,<23`; `npm --version` satisfies `>=10,<11` |
| 4 | `builds/typescript` | `npm run build` | yes | 1200 | `node --version` satisfies `>=22,<23`; `npm --version` satisfies `>=10,<11` |
| 5 | `builds/typescript/client_web` | `npm ci` | yes | 1200 | `node --version` satisfies `>=22,<23`; `npm --version` satisfies `>=10,<11` |
| 6 | `builds/typescript/client_web` | `npm run lint` | yes | 1200 | `node --version` satisfies `>=22,<23`; `npm --version` satisfies `>=10,<11` |
| 7 | `builds/typescript/client_web` | `npm run typecheck` | yes | 1200 | `node --version` satisfies `>=22,<23`; `npm --version` satisfies `>=10,<11` |
| 8 | `builds/typescript/client_web` | `npm test` | yes | 1200 | `node --version` satisfies `>=22,<23`; `npm --version` satisfies `>=10,<11` |
| 9 | `builds/typescript/client_web` | `npm run build` | yes | 1200 | `node --version` satisfies `>=22,<23`; `npm --version` satisfies `>=10,<11` |
| 10 | `builds/mcp_release` | `npm ci` | yes | 1200 | `node --version` satisfies `>=22,<23`; `npm --version` satisfies `>=10,<11` |
| 11 | `builds/mcp_release` | `npm test` | yes | 1200 | `node --version` satisfies `>=22,<23`; `npm --version` satisfies `>=10,<11` |
| 12 | `builds/mcp_release` | `npm run build` | yes | 1200 | `node --version` satisfies `>=22,<23`; `npm --version` satisfies `>=10,<11` |

## Notes

- This blueprint intentionally does not modify runtime, dependency, lockfile, configuration, CI, test, installer, security, release, credential, or existing documentation files.
- This blueprint intentionally does not include unresolved placeholders.
