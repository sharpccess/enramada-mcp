# Enramada MCP — Living Mind Maps

[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-com.tropikalstudio%2Fenramada-2ea44f)](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.tropikalstudio%2Fenramada)
[![Glama MCP connector](https://glama.ai/mcp/connectors/com.tropikalstudio/enramada/badges/score.svg)](https://glama.ai/mcp/connectors/com.tropikalstudio/enramada)

Public remote **MCP server** for [Tropikal Enramada](https://enramada.tropikalstudio.com): turn an idea into a mind map, get a free PNG poster with a QR code, and open the **live animated map** (auto tour, edit, share) for 4 days. No account, no API key.

- Official MCP Registry: `com.tropikalstudio/enramada` (v1.3.1)
- Agent guide: https://enramada.tropikalstudio.com/agentes/#mcp

## Endpoint

| | |
| --- | --- |
| URL | `https://enramada.tropikalstudio.com/mcp` (also works with trailing slash `/mcp/`) |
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
| `enramada_crear_poster_publico` | Create a temporary mind map from a title and an indented outline. Required: `title`, `outline`. Optional: `preset`, `size` (`landscape`/`square`/`portrait`), `lang` (`es`/`en`/`pt`/`fr`/`de`/`ko`/`zh`/`ja`/`it`/`id`/`vi`) and, since server **v1.1.0**, `theme`, `liveBackdrop`, `linkStyle` and `nodeIcons`. Returns the map ID, live `viewUrl`, `renderUrl`/`renderUrlAuto` to bake the PNG in the agent's browser, share card and `tellUser`. |
| `enramada_leer_mapa_publico` | Read the outline, metadata and full `.enramada` document (with the applied visual options) of an existing temporary map by ID (until it expires). |
| `enramada_info_publica` | Public info: server version, limits, presets, `visualOptions` (all enums and `preset` vs `theme` rules), endpoints, privacy and delivery rules. |

Prompts: `crear_poster_publico` (ES), `create_public_poster` (EN).
Resources: `enramada://public/prompt-card`, `enramada://public/info`, `enramada://public/guide`.

## Optional visual options (server v1.1.0)

All four are optional and also accepted by the public REST endpoint `POST /api/public.php` (same JSON body, plus `nodeIcons` as a JSON string on GET). Limits are unchanged: max 80 nodes, max 6 levels, max 6000 characters of `outline`, TTL 4 days. Omitting them produces the exact same map, response shape and PNG rendering as v1.0.1.

| Parameter | Type | Accepted values |
| --- | --- | --- |
| `theme` | string enum | Worlds: `alien`, `halloween`, `christmas`, `love`, `war`, `terror`, `joy`, `party`, `action`, `day-of-the-dead`. Presets usable as theme: `lanzamiento`, `clase`, `proyecto`, `ciencia`, `negocio`, `fiesta`, `navidad`. Case-sensitive. |
| `liveBackdrop` | string enum | `none` plus 31 living backdrops from the editor catalog: `starfield`, `aurora`, `nebula`, `galaxy`, `planets`, `bubbles`, `waves`, `ripples`, `petals`, `rain`, `snow`, `storm`, `ash`, `bokeh`, `golddust`, `fireflies`, `sparks`, `grid`, `plasma`, `tunnel`, `hex`, `highway`, `ridge`, `corridor`, `dome`, `cubes`, `mesh`, `circuit`, `datanet`, `forest`, `ocean`. |
| `linkStyle` | string enum | Any of the 20 link IDs (`trunk`, `cable`, `energy`, `vine`, `ribbon`, `chain`, `bolt`, `tentacle`, `coral`, `nerve`, `spine`, `bark`, `liana`, `neon`, `crystal`, `articulado`, `estela`, `snake`, `transformer`, `pellets`) **or** their English labels (`Trunk`, `Cable`, `Energy`, `Vine`, `Ribbon`, `Chain`, `Bolt`, `Tentacle`, `Coral`, `Nerve`, `Spine`, `Forest`, `Liana`, `Living light`, `Crystal`, `Articulated`, `Light trail`, `Snake`, `Transformer`, `Pac lane`). Applies to every link. |
| `nodeIcons` | object | Map `{"node title or node id": icon}` with `icon` in `idea`, `question`, `alert`, `check`, `flag`, `star`, `priority1`, `priority2`, `priority3`, `heart`. Response adds `nodeIcons: { appliedNodes, unmatchedKeys }`; unmatched keys are warnings, not errors. |

How `preset` and `theme` interact:

- `preset` chooses the base recipe (layout, link defaults, starter backdrop and, if it is a world preset, palette). Without `theme`, behavior is unchanged.
- `theme` sets the visual world/palette on the document (`christmas` → `navidad`, `love` → `amor`, `war` → `guerra`, `joy` → `alegria`, `party` → `fiesta`, `action` → `accion`, `day-of-the-dead` → `muertos`; preset-theme keys map to their theme) and **wins over `preset`'s theme**. If `theme` is a world and `preset` is omitted, the base recipe is picked automatically from the content by the deterministic core (no AI, no tokens). If `preset` is a non-world preset, its recipe stays as the base and `theme` overrides the palette.
- `liveBackdrop` overrides `doc.backdrop` and sets `posterLiveBackdrop: true`, so **both** the live viewer (`viewUrl`) and the baked PNG show the living backdrop (or plain theme background when `none`). When omitted, the document keeps the recipe backdrop and the PNG keeps its classic gradient.
- Validation runs **before** any map is stored or rate-limit mint budget is consumed: any invalid enum value returns JSON-RPC result with `isError: true` and `structuredContent` `{ error: "validation_failed", status: 422, message, field, validValues }` (HTTP 200 on `/mcp`; HTTP 422 on REST), without creating a row in `public_mints` or an object in R2.

The saved `.enramada` document stores `theme`, `backdrop`, per-node `link` and per-node `icon` (when `nodeIcons` matched), so `enramada_leer_mapa_publico`, `viewUrl` and `renderUrl` all honor them.

Example `tools/call` with visual options:

```bash
curl -sS https://enramada.tropikalstudio.com/mcp/ \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/call",
    "params": {
      "name": "enramada_crear_poster_publico",
      "arguments": {
        "title": "Navidad en equipo",
        "outline": "Menú\n  Entrantes\n  Postres\nTradiciones\n  Villancicos\n  Regalos",
        "theme": "christmas",
        "liveBackdrop": "snow",
        "linkStyle": "crystal",
        "nodeIcons": { "Menú": "heart", "Tradiciones": "star" }
      }
    }
  }'
```

## Tablero analítico (server v1.2.0)

`enramada_crear_poster_publico` keeps its exact schema (`title` + `outline` + visual options; `additionalProperties: false`): **it does not accept `tablero`**. Analytical boards live on Agent JSON nodes (`node.tablero`) and are created via **HTTP `POST /api/public.php`** with `{"map": {…Agent JSON…}}` and `Authorization: Bearer enramada_pub_7e3a9c1d5f2b8e4a6c0d9f1b3e5a7c2d` (public key by design; no account).

**Keys inside `tablero` must ALWAYS be in Spanish** (`tipo`, `filas`, `columnas`, `celdas`, `texto`, `nota`, `marca`, `valor`, `peso`, `lado`, `grupo`, `estado`, `veredicto`, `acabado`, `totales`). If you write `type`, `rows`, `columns`, `cells` or `text` — or an invalid `tipo` — normalization **silently drops `tablero` with `ok: true`** (no error!). Node-level fields (`title`, `note`, `children`, `lang`) stay in English.

| `tipo` | What it stores | Key rules |
| --- | --- | --- |
| `pros` | Pros & cons | `filas[].lado`: `"pro"` or `"contra"`, optional `nota`; `veredicto` kept (no `columnas`/`celdas`) |
| `foda` | SWOT / FODA | `filas[].grupo`: `"f"`, `"d"`, `"o"` or `"a"`, optional `nota` (no `veredicto`) |
| `checklist` | Checklist | `filas[].estado`: `"pendiente"`, `"hecho"`, `"riesgo"` or `"bloqueado"`, optional `nota` (no `veredicto`) |
| `comparador` | Feature matrix | `columnas` `[{id, texto}]` (≤10); `filas[].celdas` keyed by column id with `marca` (`si`/`no`/`parcial`/`na`) and/or `texto` (≤80); `valor`, `peso` and `veredicto` are dropped |
| `decision` | Weighted decision | `columnas` + `filas[].peso` (1–100, default 10); `celdas` keep **ONLY `valor`** (0–10, `marca`/`texto` dropped); `veredicto` kept |
| `tabla` | Data table | `columnas`, `totales: true` (only `tabla`); `celdas` keep `marca`, `valor` (0–50000) and `texto` (≤80) |

Limits and verification: `filas` ≤24, `texto` of row ≤120, `nota` ≤160, `veredicto` ≤200 (`pros`/`decision` only), `acabado` `"vivo"` (default) or `"sobrio"`, `w` 320–1600 and `h` 200–1100. Pass `"map"` and `"outline"` **never together** (422). Limits: ≤80 nodes, ≤6 levels, body ≤64 KB, TTL 4 days, 4 mints/min per IP. Verify by reading back `GET https://enramada.tropikalstudio.com/api/public.php?id=<id>` (or MCP `enramada_leer_mapa_publico` `{id}` → `result.structuredContent.doc`) and checking `tablero` survived on the node.

```bash
curl -sS https://enramada.tropikalstudio.com/api/public.php \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer enramada_pub_7e3a9c1d5f2b8e4a6c0d9f1b3e5a7c2d' \
  -d '{
    "size": "landscape",
    "map": {
      "title": "Lanzamiento",
      "lang": "es",
      "root": {
        "title": "Lanzamiento",
        "children": [
          { "title": "Ventajas y riesgos", "tablero": { "tipo": "pros", "filas": [
            { "texto": "Llegada temprana", "lado": "pro" },
            { "texto": "Coste inicial", "lado": "contra" }
          ], "veredicto": "Lanzar en fases" } }
        ]
      }
    }
  }'
```

The same `map` with `tablero` also works in authenticated API v1 (`POST /api/v1/validate.php` to validate and `POST /api/v1/maps.php` with a Bearer account token). The PNG is a still image; the tablero is interactive in the live map. Full details: https://enramada.tropikalstudio.com/agentes/#tablero-mcp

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
