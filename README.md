# Vestigee Family Records — MCP server

A free, hosted [MCP](https://modelcontextprotocol.io) server for genealogy. Ask your AI assistant about a
family name and it answers with real numbers from open-data archives indexed by
[Vestigee](https://www.vestigee.com): how many death records, military registers, censuses and immigration
lists exist for that surname, a small preview of the people in them, and where the name comes from.

```
https://www.vestigee.com/api/mcp
```

Free. No sign-in, no API key. Streamable HTTP, stateless.

## Example

> Are there any records on the Moreau family?

The assistant calls `search_family_records` with `{"surname": "Moreau"}` and gets (December 2026):

```
Moreau: 51,851 records.
50,276 death records, 1,072 military records, 502 immigration records, 1 census entry.

A sample of 10 (dates and places are blurred):

| Name                | Record          | Period | Area                |
|---------------------|-----------------|--------|---------------------|
| MOREAU René         | Died for France | 1910s  | Meuse (55)          |
| MOREAU Joseph Henri | Died for France | 1910s  | Seine-et-Marne (77) |
| MOREAU José Martinho| 1920 census     | 1920s  | São Paulo           |
| …                   |                 |        |                     |
```

## Tools

| Tool | What it does | Arguments |
|---|---|---|
| `search_family_records` | Counts the historical records for a surname by kind of record (death, military, census, immigration, directory), with a preview of up to 10 people (name, kind of record, decade, region) and a link to the full records. | `surname` (required), `given_name`, `country`, `lang` |
| `surname_origin` | Meaning, language of origin and history of a family name. | `surname` (required), `lang` |

Both tools are read-only.

## Connect

**Claude Code**

```bash
claude mcp add --transport http vestigee https://www.vestigee.com/api/mcp
```

**Claude Desktop**: Settings → Connectors → Add custom connector, and paste the URL above. On a version
without custom connectors, add this to `claude_desktop_config.json`:

```json
{ "mcpServers": { "vestigee": { "command": "npx", "args": ["-y", "mcp-remote", "https://www.vestigee.com/api/mcp"] } } }
```

**Cursor** (`~/.cursor/mcp.json`)

```json
{ "mcpServers": { "vestigee": { "url": "https://www.vestigee.com/api/mcp" } } }
```

**Any other MCP client** that speaks Streamable HTTP: point it at the URL above.

**Try it with curl**

```bash
curl -s https://www.vestigee.com/api/mcp -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"search_family_records","arguments":{"surname":"Moreau"}}}'
```

## Privacy

The people in these records are real, so the preview is deliberately limited:

- Only the decade and the region are shown: never an exact date, a town, parents, a spouse or a document.
- Recent deaths (the last 25 years) are counted but never named. Censuses, registers and arrivals are named
  only once they are 75 years old, and someone known only by a birth year only once born 100 years ago.
- At most 10 people per search.

The full records are on [vestigee.com](https://www.vestigee.com).

## Limits

30 tool calls a minute and 500 a day per IP address. The handshake (`initialize`, `tools/list`) is not
counted.

## About this repository

The server is hosted by Vestigee; this repository holds its description (`server.json` for the
[MCP registry](https://registry.modelcontextprotocol.io)) and this documentation. The data comes from public
open-data archives, credited in each answer as their licences require.

Questions or problems: open an issue.

## License

[MIT](LICENSE)
