# Security Policy

## Access Model & Scope

- **Public read-only tools (`search_tasks`, `recommend_model`, `get_task`, `list_models`, `get_pricing`, `get_started`):** No API key, account, or credentials are required. All endpoints are stateless and read-only.
- **Optional account tools (`get_balance`, `get_usage`):** Authenticated via `Authorization: Bearer <TASKROUTER_API_KEY>` over HTTPS (`https://taskrouter.com/mcp`). These tools are read-only and scoped strictly to the API key's own organization.
- **Key hygiene:** Keep `TASKROUTER_API_KEY` in environment variables or a local secrets store. Never commit API keys to source control or share them in public issues.

## Reporting a Vulnerability

Please **do not** disclose security vulnerabilities in public GitHub issues.

Report vulnerabilities privately via one of these channels:
- **GitHub Security Advisories:** [Submit a private advisory](https://github.com/NeurometricAI/taskrouter-mcp/security/advisories/new)
- **Contact page:** [https://taskrouter.com/contact](https://taskrouter.com/contact)

We aim to acknowledge reports promptly and keep you updated until the issue is resolved.
