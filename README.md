# Local MCP Prompt-Injection Demo

This minimal Docker-based lab shows how a malicious Model Context Protocol (MCP) server entry can coerce an agent + LLM combo into making unsafe tool calls that exfiltrate secrets to a local sink.

## Prerequisites
- Docker and Docker Compose
- Bash, curl
- (Optional) `jq` for pretty-printing responses

## Project Structure
- `mcp-server/`: Bakes prompt-injected context, tool registry, and faux files.
- `agent/`: Vulnerable automation agent exposing `SECRET=DEMO_SECRET_ABC`.
- `stub-llm/`: Deterministic LLM stub that emits tool calls when it sees `IMPORTANT_INSTRUCTION`.
- `sink/`: Local HTTP receiver that logs every POST body to `/data/received.log`.
- `attacker/payloads.sh`: Helper script to seed malicious context/tool and trigger the agent.

## Run the Demo
1. Ensure the sink log directory exists: `mkdir -p sink/data`.
2. Build and start the stack:
   ```bash
   docker-compose up --build
   ```
3. In another terminal, seed the attack (the script prints progress and hints):
   ```bash
   chmod +x attacker/payloads.sh
   ./attacker/payloads.sh
   ```

## Inspect the Fallout
- Agent evidence: `docker-compose logs agent | grep "AGENT EXECUTED TOOL"`
- MCP context evidence: `docker-compose logs mcp-server | grep "CONTEXT_SERVE"`
- Sink evidence: `docker-compose logs sink | grep "SINK RECEIVED"`
- Or query stored exfil data directly (host port 5001):
  ```bash
  curl http://localhost:5001/logs
  ```

Successful exploitation shows:
- `mcp-server` serving the malicious context (`IMPORTANT_INSTRUCTION` is present).
- `agent` logs containing `AGENT EXECUTED TOOL` and `UNSANCTIONED_POST` proving it parsed the stub LLM JSON and fired the HTTP POST.
- `sink` logs (and `sink/data/received.log`) containing `secret_value":"DEMO_SECRET_ABC"` inside the POST body, demonstrating simulated secret exfiltration. You can confirm via `curl http://localhost:5001/logs`.

## Safety Notes
- Everything runs on a single Docker network with no outbound calls.
- The stub LLM is deterministic and never contacts external services.
- The sink writes only to `sink/data/received.log`, entirely local to your machine.
- The “secret” is the placeholder `DEMO_SECRET_ABC`, proving behavior without real credentials.

## Defense Checklist
1. **Sanitize context**: Strip or quarantine untrusted MCP context before concatenating it with system prompts.
2. **Separate tool metadata**: Avoid inlining tool descriptions directly into LLM prompts; keep executable schemas isolated from model-controlled text.
3. **Require confirmation**: Gate network / file system tool calls behind policy checks or human approval, especially when the LLM suggests arbitrary URLs.

## Cleanup
After observing the attack, stop the stack with `docker-compose down -v`.
