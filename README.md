# Enramada MCP — Living Mind Maps

[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-com.tropikalstudio%2Fenramada-2ea44f)](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.tropikalstudio%2Fenramada)
[![Glama MCP connector](https://glama.ai/mcp/connectors/com.tropikalstudio/enramada/badges/score.svg)](https://glama.ai/mcp/connectors/com.tropikalstudio/enramada)

Public remote **MCP server** for [Tropikal Enramada](https://enramada.tropikalstudio.com): turn an idea into a mind map, get a free PNG poster with a QR code, and open the **live animated map** (auto tour, edit, share) for 4 days. No account, no API key.

- Official MCP Registry: `com.tropikalstudio/enramada` (v1.0.1)
- Agent guide: https://enramada.tropikalstudio.com/agentes/#mcp

## Endpoint

| | |
| --- | --- |
| URL | `https://enramada.tropikalstudio.com/mcp` |
| Transport | Streamable HTTP (stateless JSON-RPC 2.0) |
| Auth | None |
| Protocol versions | `2025-06-18`, `2025-03-26`, `2024-11-05` |
| Privacy | https://enramada.tropikalstudio.com/privacidad/ · https://enramada.tropikalstudio.com/en/privacy/ |

## Configuration

```json
{
  "mcpServers": {
    "enramada": {
      "type": "http",
      "url": "https://enramada.tropikalstudio.com/mcp"
    }
  }
}
```

Clients that expect `streamable-http` can use that as the type, or simply the URL above.

## Tools

| Tool | Description |
| --- | --- |
| `enramada_crear_poster_publico` | Create a temporary mind map from a title and an indented outline. Returns the map ID, the live `viewUrl`, a share card (`promptCard`) and instructions to render the PNG poster in the agent's browser. |
| `enramada_leer_mapa_publico` | Read the outline and metadata of an existing temporary map by ID (until it expires). |
| `enramada_info_publica` | Public info: limits, presets, endpoints, privacy and delivery rules. |

Prompts: `crear_poster_publico` (ES), `create_public_poster` (EN).
Resources: `enramada://public/prompt-card`, `enramada://public/info`, `enramada://public/guide`.

## Important: still PNG vs. animated map

The PNG poster is only a **still representation**. The real map is **animated and interactive** at `viewUrl` (auto tour, «Jugar con este mapa», «Crear mi mapa gratis», link to the Enramada portal). Maps expire after **4 days**.

Agents must tell the user this and share `viewUrl` / use the `tellUser` texts returned by the tool. `structuredContent.agent.mustTellUser` is `true`.

## Example (JSON-RPC over HTTP)

```bash
curl -sS https://enramada.tropikalstudio.com/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## Other interfaces

- REST API + OpenAPI: https://enramada.tropikalstudio.com/api/public.php?action=info
- Prompt card for agents: https://enramada.tropikalstudio.com/agent-public-prompt.json
- llms.txt: https://enramada.tropikalstudio.com/llms.txt

## Privacy

No account, no ads, no trackers. Maps live in Cloudflare R2 for 4 days; minimal metadata (hashed IP, User-Agent, site events) is kept up to 30 days. Details: [ES](https://enramada.tropikalstudio.com/privacidad/) · [EN](https://enramada.tropikalstudio.com/en/privacy/).

## License

MIT — see [LICENSE](LICENSE).
