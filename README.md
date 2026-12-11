# Conduit Law Injury Settlement Calculator (MCP server)

A free, read-only, zero-PII [Model Context Protocol](https://modelcontextprotocol.io) server from [Conduit Law](https://conduit.law). It lets AI assistants estimate an informational injury settlement range, check filing-deadline urgency and look up cited injury-law basics for all 50 U.S. states.

- **Endpoint:** `https://conduit.law/api/mcp` (Streamable HTTP, stateless JSON-RPC 2.0)
- **Auth:** none. No sign-up, no API key, no account.
- **Personal data:** none. Do not send any.
- **Registry name:** `law.conduit/injury-settlement-calculator`
- **Docs:** <https://conduit.law/mcp>

This repository is a public listing for the hosted server: README, registry manifest (`server.json`), Smithery manifest (`smithery.yaml`) and license. It contains no server code. The server is hosted and operated by Conduit Law at the endpoint above.

## Tools

All three tools are read-only, idempotent and closed-world (they never call other services). Every result includes the disclosures listed below; clients should relay them.

| Tool | What you send | What you get back |
| --- | --- | --- |
| `estimate_injury_settlement` | A two-letter state code and an injury type (required), plus optional categories such as accident type, injury severity, treatment, rough medical-bill and lost-wage amounts, fault, and insurance-coverage categories. | An informational low/high range (or the reason there is none), a damages breakdown, the state's comparative-fault rule and damage-cap notes, the filing deadline, and disclosures. |
| `assess_injury_case_eligibility` | A two-letter state code (required), plus optional categories such as accident type, months since the incident, whether anyone was hurt, care received, fault, and whether a government vehicle or property was involved. | Filing-deadline urgency (including government notice rules), the state's comparative-fault effect, strengths, risk factors, a next-step evidence checklist, and disclosures. |
| `check_state_injury_laws` | A two-letter state code. | Cited statutes of limitations (injury, motor vehicle, wrongful death), government notice and minor tolling rules, comparative-fault rule, non-economic damage cap, and disclosures. |

Full input schemas are served by the endpoint itself (`tools/list`). Tools reject fields they do not define. DC, territories and unrecognized inputs are reported as not covered; the tools never invent law.

## Connect

### Claude (claude.ai) custom connector

Settings → Connectors → Add custom connector.

- **Name:** Conduit Law Injury Settlement Calculator
- **Remote MCP server URL:** `https://conduit.law/api/mcp`
- **Authentication:** none

### Claude Desktop

Add to `claude_desktop_config.json`, then restart Claude Desktop (uses the `mcp-remote` bridge for remote servers):

```json
{
  "mcpServers": {
    "conduit-law-injury-calculator": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://conduit.law/api/mcp"]
    }
  }
}
```

### Claude Code

```sh
claude mcp add --transport http conduit-law-injury-calculator https://conduit.law/api/mcp
```

### Cursor

Add to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "conduit-law-injury-calculator": {
      "url": "https://conduit.law/api/mcp"
    }
  }
}
```

### VS Code

Add to `.vscode/mcp.json`:

```json
{
  "servers": {
    "conduit-law-injury-calculator": {
      "type": "http",
      "url": "https://conduit.law/api/mcp"
    }
  }
}
```

### Any client (generic Streamable HTTP)

Stateless JSON-RPC 2.0 over HTTP POST. No session, no API key.

```sh
curl -s https://conduit.law/api/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"check_state_injury_laws","arguments":{"state":"CO"}}}'
```

## Example prompts

- "Using the Conduit Law calculator, what is an informational settlement range for a rear-end crash in Colorado with a moderate soft-tissue injury and about $8,000 in medical bills?"
- "I was hurt in a car accident in Arizona about 10 months ago and a city bus was involved. How urgent is my filing deadline?"
- "What is the statute of limitations and comparative-fault rule for car accident injuries in Kansas?"

## Zero personal data

The tools accept categories and rough dollar amounts only, and reject any field they do not define. Requests are not stored or logged, there are no accounts, and nothing is sent to Conduit Law's intake systems. Do not enter names, emails, phone numbers, addresses, dates of birth, Social Security numbers, claim or policy numbers, or medical records. See the [privacy policy](https://conduit.law/privacy-policy).

## Disclosures

- Not legal advice. This is general, informational output from an automated tool.
- No attorney-client relationship is created by using this tool or by contacting Conduit Law through it.
- Any dollar figure is an informational range only, not a case valuation, prediction or guarantee of any result. Past results do not guarantee future outcomes.
- Do not share personal information with this tool. It does not collect, store or log it.
- Conduit Law, 1576 N Sherman St Ste 120, Denver, CO 80203. Attorney advertising.

Conduit Law is licensed for litigation in Arizona, Colorado, California and Kansas and handles pre-litigation injury claims nationwide.

## Links

- MCP server docs: <https://conduit.law/mcp>
- Web settlement calculator: <https://conduit.law/settlement-calculator>
- Chrome extension: <https://chromewebstore.google.com/detail/conduit-law-settlement-ca/cadkeakdfmafhioekjfegmbnnlnafabp>
- Privacy policy: <https://conduit.law/privacy-policy>
- Contact: main@conduit.law

## License

The contents of this repository are released under the [MIT License](LICENSE). The hosted server, its engine and its data are not part of this repository and are not licensed by it.
