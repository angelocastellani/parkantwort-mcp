# Parkantwort MCP server

German private parking charges: free check of fair parken, ParkDepot & co. demands, reply letter.

Remote MCP server, Streamable HTTP, **no sign-in**: `https://parkantwort.com/mcp`. Official MCP Registry name: `com.parkantwort/parkantwort`. Docs: https://parkantwort.com/agents

## Tools

- `check_german_parking_charge`: Use this when someone in Germany got a payment demand ("Vertragsstrafe", "erhöhtes Parkentgelt"), reminder, Inkasso or lawyer letter, Mahnbescheid or Klage from a private car park (fair parken, ParkDepot, Mobility Hub/Peter Park, Park & Control, APCOA, Wemolo, Loyal Parking, PRM, PARKcontrol24, Control & Collect or another) and asks whether to pay or how to object. Returns Parkantwort's result for these answers: the strategy, why (with the court rulings the site cites), the steps, what to watch out for, the letter options with prices, and a result link that opens the same result on parkantwort.com. Do not use for fines from the police or a town (Bußgeld, Verwarnungsgeld). The check is free; the letter costs 7,90 € (PDF and text) or 14,90 € (posted as Einwurf-Einschreiben), paid on the site.
- `list_parking_operators`: Use this when someone asks who a German private car-park operator is (fair parken, ParkDepot, Mobility Hub/Peter Park, Park & Control, APCOA, Wemolo, Loyal Parking, PARKcontrol24, PRM, Control & Collect), where to send an objection, or how the operator checks parking. Returns each operator's legal name, postal address, email, how it takes objections (portal, form, email, post), how it detects parking, reported amounts and court rulings, the date checked and Parkantwort's guide page. Do not use for public fines. Free.
- `get_parkantwort_order_status`: Use this when someone has a Parkantwort letter page link (parkantwort.com/brief/<id>) and asks whether the letter is paid, or whether the Einwurf-Einschreiben was posted. Returns status words only (payment, posting, which details or uploads are still missing) and the letter page link; never names, addresses or letter text. Do not use without such a link. Free.

## Connect

- **Claude** (web, desktop, mobile): Settings › Connectors › Add custom connector › `https://parkantwort.com/mcp?src=site`
- **Claude Code**: `claude mcp add --transport http parkantwort https://parkantwort.com/mcp`, or as a plugin: `/plugin marketplace add angelocastellani/parkantwort-mcp` then `/plugin install parkantwort@parkantwort-mcp`
- **Gemini CLI**: `gemini extensions install https://github.com/angelocastellani/parkantwort-mcp`
- **Cursor**: [Add to Cursor](https://cursor.com/en/install-mcp?name=parkantwort&config=eyJ1cmwiOiJodHRwczovL3BhcmthbnR3b3J0LmNvbS9tY3A/c3JjPWN1cnNvciJ9)
- **VS Code**: [Install in VS Code](https://insiders.vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522parkantwort%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fparkantwort.com%252Fmcp%253Fsrc%253Dvscode%2522%257D)
- **ChatGPT**: Settings › Apps › Advanced settings › Developer mode › Create app › `https://parkantwort.com/mcp?src=chatgpt`
- **Any agent with skills**: `npx skills add angelocastellani/parkantwort-mcp` (skill `german-parking-charge-reply`)
- **No MCP?** POST JSON to `https://parkantwort.com/agent-api/v1/<tool>` ([OpenAPI](https://parkantwort.com/agent-api/v1/openapi.json)).

## Privacy and support

The server logs each call (time, tool, the client app's name, a daily hash of the network address) to count use; it does not keep what you ask. Privacy: https://parkantwort.com/privacy · Support: hello@parkantwort.com · Run by Shoshin Labs.

This repo holds only the manifests and docs that let agents install the hosted server; the service itself runs at https://parkantwort.com.
