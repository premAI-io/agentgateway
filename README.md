# Prem Agent Gateway

The gateway data plane for [Prem's agent marketplace](https://github.com/premAI-io/agent-marketplace):
a Rust proxy that fronts every marketplace agent with its own cryptographic identity,
routes LLM / MCP / A2A / AWS traffic, and enforces per-agent authorization at the protocol level.

This repository is maintained by Prem as a standalone project. It began as a derivative of
[agentgateway](https://github.com/agentgateway/agentgateway) (Apache-2.0) and retains that
history and license; see [LICENSE](LICENSE).

## What it does for the marketplace

- **Agent identity** — each agent gets a gateway-minted JWT identity (`jwt.agent_id`);
  every backend policy pins to it, so an agent can only reach what its manifest granted.
- **Tool-level authorization** — CEL policies gate individual MCP tools
  (`mcp.tool.name`), verified to hold at the protocol level, not just in the UI.
- **Identity extension** — backendAuth turns the agent's identity into downstream
  credentials: AWS AssumeRole via OIDC federation, OAuth token exchange (RFC 8693),
  cross-app access, API-key injection.
- **LLM conversion** — translates the OpenAI Responses API (used by Codex-based
  harnesses) to Bedrock Converse, including namespace/MCP tool flattening.

## Prem patches on top of upstream

| Commit | What |
| --- | --- |
| `973b63da` | Responses API: accept replayed assistant messages in input |
| `fa09a505` | Keep `RequestType` dyn-compatible (`normalize_json` where `Self: Sized`) |
| `b6096382` | Bedrock: support Responses API namespace tools (Codex ≥0.149 MCP servers) |
| — | CI: publish the data-plane image to GHCR on every push to `main` |

## How it ships

- **Image**: pushes to `main` build `ghcr.io/premai-io/agentgateway:{main-<run>, sha-<sha>}`
  via [`marketplace-image.yaml`](.github/workflows/marketplace-image.yaml).
- **Chart**: the Helm chart under `controller/install/helm/` is consumed directly by
  Flux in the marketplace cluster (`GitRepository` → two `HelmRelease`s:
  `agentgateway-crds` and `agentgateway`).
- **Deploys**: bump `proxy.image.tag` in the marketplace repo's
  `deploy/manifests/00-platform/agentgateway-helm.yaml` via a reviewed PR.

## Development

See [DEVELOPMENT.md](DEVELOPMENT.md) for building and testing the proxy locally.
The branch `upstream-main` tracks the upstream project for cherry-picking fixes.
