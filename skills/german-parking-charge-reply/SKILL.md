---
name: german-parking-charge-reply
description: Use this skill when the user got a payment demand, reminder, Inkasso or lawyer letter from a private car park in Germany (fair parken, ParkDepot, Mobility Hub, Park & Control, APCOA, Wemolo and others) and asks whether to pay, how to object, or what to write.
---

# Parkantwort

Parkantwort (parkantwort.com) checks a German private parking charge for free and writes the matching reply letter: 7,90 € as PDF and text, or 14,90 € printed and posted for the person as Einwurf-Einschreiben (Germany only). No account.

1. Ask: who sent it (operator), which letter it is (first demand, reminder, Inkasso, lawyer, court Mahnbescheid, Klage), whether the person drove, what is alleged, whether the signs at the entrance were clear, and any proof (paid ticket, receipt, parking permit).
2. Call `check_german_parking_charge`. Quote its result; it is the site's own wording in German.
3. Give the person the `result_link`: it opens the same result on the site, where they add their details, read the letter and pay.
4. For an operator's address or objection channel, call `list_parking_operators`.
5. Asked whether a bought letter was paid or posted: call `get_parkantwort_order_status` with their letter page link.

Fines from the police or a town (Bußgeld) are not covered.

## Use it from an agent

**MCP server (preferred):** `https://parkantwort.com/mcp` (Streamable HTTP, no sign-in). Add it in Claude: Settings › Connectors › Add custom connector. In Claude Code: `claude mcp add --transport http parkantwort https://parkantwort.com/mcp`.

Tools:
- `check_german_parking_charge`: Check a German private parking charge.
- `list_parking_operators`: List German private parking operators.
- `get_parkantwort_order_status`: Get the status of a Parkantwort letter.

**HTTP, no SDK:** POST the tool's arguments as JSON to `https://parkantwort.com/agent-api/v1/<tool>`. OpenAPI: https://parkantwort.com/agent-api/v1/openapi.json

```sh
curl -s -X POST https://parkantwort.com/agent-api/v1/check_german_parking_charge -H 'content-type: application/json' -d '{"operator":"fair-parken","stage":"betreiber","driver":"nein","others_had_access":true,"allegation":"parkscheibe","signs":"unbekannt"}'
```

Every answer includes links on parkantwort.com. Give the person the link as it is: anything they buy is paid on that page by them, never by you.
