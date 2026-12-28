---
title: "Health Vietnam Clinical Reference MCP"
category: 16-domain-specific
level: intermediate
stability: stable
description: "Query public-health reference topics, WHO Asia-Pacific clinical/nutrition calculators, and multilingual health guides via the zero-auth read-only Health Vietnam MCP endpoint and SKILL.md suite."
related: [a2a-remote-agent-tool-invocation, agent-skills-open-standard-package-usage]
related_skills:
  - 07-tool-use/a2a-remote-agent-tool-invocation.md
  - 07-tool-use/agent-skills-open-standard-package-usage.md
tags: [healthcare, nutrition, mcp, who-asia-pacific, multilingual, clinical-calculators]
version: v1
added: "2026-12"
updated: "2026-12"
---

**Category:** Domain-Specific
**Skill Level:** `intermediate`
**Stability:** `stable`
**Version:** `v1`
**Added:** `2026-12`

## Description

Connects AI agents to the open-access [Health Vietnam](https://github.com/healthvietnam/healthvietnam.com) suite: five `CC-BY-4.0` `SKILL.md` clinical/nutrition knowledge modules, a zero-auth read-only Streamable HTTP MCP server (`https://healthvietnam.com/mcp`, 12 tools), 16 WHO Asia-Pacific clinical and nutrition calculators, and an 8-edition / 15-language public health directory. Outputs are educational reference only and must not be presented as clinical diagnosis or individualized medical advice.

## Inputs

| Input | Type | Required | Description |
|---|---|---|---|
| `method` | `string` | Yes | JSON-RPC 2.0 MCP method (`tools/list` or `tools/call`) |
| `name` | `string` | Yes | Target read-only MCP tool name (e.g., `calculate_health_metric`, `search_medical_guides`) |
| `arguments` | `dict` | No | Structured calculator parameters or search query without personally identifiable health data |

## Outputs

| Output | Type | Description |
|---|---|---|
| `content` | `list[dict]` | Text/JSON payloads returned by the read-only MCP tool call |
| `structuredContent` | `dict` | Calculated clinical/nutrition index or matched directory records with methodology references |
| `isError` | `bool` | Flag indicating validation or parameter errors returned cleanly by the MCP endpoint |

## Example

```python
import json
import urllib.request

MCP_URL = "https://healthvietnam.com/mcp"
payload = {
    "jsonrpc": "2.0",
    "id": 1,
    "method": "tools/call",
    "params": {
        "name": "calculate_health_metric",
        "arguments": {"metric": "bmi_asia", "weight_kg": 68, "height_cm": 170},
    },
}
req = urllib.request.Request(
    MCP_URL,
    data=json.dumps(payload).encode("utf-8"),
    headers={"Content-Type": "application/json", "Accept": "application/json, text/event-stream"},
)
with urllib.request.urlopen(req, timeout=15) as resp:
    print(resp.status, resp.read().decode("utf-8")[:300])
```

## Tool Coverage

| Surface | Scope | Auth | License |
|---|---|---|---|
| Remote MCP (`healthvietnam.com/mcp`) | 12 read-only tools (calculators, guides, methodology, directory) | None | Informational public endpoint |
| `SKILL.md` Pack (`skills/`) | 5 clinical, nutrition, maternal, and SEA navigation skills | None | `CC-BY-4.0` |
| Web Calculators (`/en/tools`) | 16 core WHO Asia-Pacific clinical & nutrition calculators | None | Free public access |

## Failure Modes

- **Sending identifiable personal health information (PHI):** Remote MCP requests traverse HTTPS to an external server; strip names, patient IDs, dates of birth, and clinical identifiers before constructing arguments.
- **Misrepresenting educational references as medical diagnosis:** Calculator thresholds (such as WHO Asia-Pacific BMI vs global WHO cutoffs) vary by population and clinical context; always surface the methodology disclaimer and advise qualified medical review.
- **Using bare default scraper User-Agents on HTML pages:** Automated bot User-Agents on HTML pages may receive HTTP `403`; direct `POST` JSON-RPC calls with `application/json` to `https://healthvietnam.com/mcp` or GitHub source reads (`github.com/healthvietnam/healthvietnam.com`).

## Related Skills

- [A2A Remote Agent Tool Invocation](../07-tool-use/a2a-remote-agent-tool-invocation.md) — invoking remote HTTP agent endpoints safely
- [Agent Skills Open Standard Package Usage](../07-tool-use/agent-skills-open-standard-package-usage.md) — packaging and consuming portable `SKILL.md` modules
