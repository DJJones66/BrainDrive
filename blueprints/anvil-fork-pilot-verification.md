# Anvil Fork Pilot Verification

## Commands

Probe requirements for every command: Node >=22,<23 and npm >=10,<11.

1. Required command
   - Working directory: `builds/typescript`
   - Timeout: timeout 1,200 seconds
   - Required probes before command:
     ```bash
     node --version
     npm --version
     ```
   - Project command:
     ```bash
     npm ci
     ```

2. Required command
   - Working directory: `builds/typescript`
   - Timeout: timeout 1,200 seconds
   - Required probes before command:
     ```bash
     node --version
     npm --version
     ```
   - Project command:
     ```bash
     npm run lint
     ```

3. Required command
   - Working directory: `builds/typescript`
   - Timeout: timeout 1,200 seconds
   - Required probes before command:
     ```bash
     node --version
     npm --version
     ```
   - Project command:
     ```bash
     npm test
     ```

4. Required command
   - Working directory: `builds/typescript`
   - Timeout: timeout 1,200 seconds
   - Required probes before command:
     ```bash
     node --version
     npm --version
     ```
   - Project command:
     ```bash
     npm run build
     ```

5. Required command
   - Working directory: `builds/typescript/client_web`
   - Timeout: timeout 1,200 seconds
   - Required probes before command:
     ```bash
     node --version
     npm --version
     ```
   - Project command:
     ```bash
     npm ci
     ```

6. Required command
   - Working directory: `builds/typescript/client_web`
   - Timeout: timeout 1,200 seconds
   - Required probes before command:
     ```bash
     node --version
     npm --version
     ```
   - Project command:
     ```bash
     npm run lint
     ```

7. Required command
   - Working directory: `builds/typescript/client_web`
   - Timeout: timeout 1,200 seconds
   - Required probes before command:
     ```bash
     node --version
     npm --version
     ```
   - Project command:
     ```bash
     npm run typecheck
     ```

8. Required command
   - Working directory: `builds/typescript/client_web`
   - Timeout: timeout 1,200 seconds
   - Required probes before command:
     ```bash
     node --version
     npm --version
     ```
   - Project command:
     ```bash
     npm test
     ```

9. Required command
   - Working directory: `builds/typescript/client_web`
   - Timeout: timeout 1,200 seconds
   - Required probes before command:
     ```bash
     node --version
     npm --version
     ```
   - Project command:
     ```bash
     npm run build
     ```

10. Required command
    - Working directory: `builds/mcp_release`
    - Timeout: timeout 1,200 seconds
    - Required probes before command:
      ```bash
      node --version
      npm --version
      ```
    - Project command:
      ```bash
      npm ci
      ```

11. Required command
    - Working directory: `builds/mcp_release`
    - Timeout: timeout 1,200 seconds
    - Required probes before command:
      ```bash
      node --version
      npm --version
      ```
    - Project command:
      ```bash
      npm test
      ```

12. Required command
    - Working directory: `builds/mcp_release`
    - Timeout: timeout 1,200 seconds
    - Required probes before command:
      ```bash
      node --version
      npm --version
      ```
    - Project command:
      ```bash
      npm run build
      ```
