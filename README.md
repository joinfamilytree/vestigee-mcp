<h1 align="center">
  <img src="https://www.vestigee.com/logo.png" alt="Vestigee" width="64" />
  <br>
  Vestigee Family Records MCP
</h1>

<p align="center">Ask your AI assistant about a family name and get real record counts from open-data archives:<br>deaths, military registers, censuses and immigration lists.</p>

<p align="center">
  <a href="https://cursor.com/en/install-mcp?name=vestigee&config=eyJ1cmwiOiJodHRwczovL3d3dy52ZXN0aWdlZS5jb20vYXBpL21jcCJ9"><img src="https://custom-icon-badges.demolab.com/badge/Install_in_Cursor-000000?style=for-the-badge&logo=cursor-ai-white" alt="Install in Cursor" /></a>
  <a href="https://vscode.dev/redirect/mcp/install?name=vestigee&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fwww.vestigee.com%2Fapi%2Fmcp%22%7D"><img src="https://custom-icon-badges.demolab.com/badge/Install_in_VS_Code-007ACC?style=for-the-badge&logo=vsc&logoColor=white" alt="Install in VS Code" /></a>
</p>

<p align="center">
  <a href="https://registry.modelcontextprotocol.io/v0/servers/com.vestigee%2Ffamily-records/versions/latest"><img src="https://img.shields.io/badge/MCP_Registry-com.vestigee%2Ffamily--records-blue" alt="Official MCP Registry" /></a>
  <img src="https://img.shields.io/badge/API_key-none-brightgreen" alt="No API key" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-lightgrey" alt="MIT licence" /></a>
  <a href="https://glama.ai/mcp/connectors/com.vestigee/family-records"><img src="https://glama.ai/mcp/connectors/com.vestigee/family-records/badges/score.svg" alt="Vestigee Family Records on Glama" /></a>
</p>

```
https://www.vestigee.com/api/mcp
```

Free and hosted: no sign-in, no API key, nothing to install. Streamable HTTP, stateless.

## Ask things like

- "Are there any records on the Moreau family?"
- "How many records are there for John Smith in the United States?"
- "Where does the surname Moreau come from?"
- "Find military records for the Martin family in France."

## Example

The assistant calls `search_family_records` with `{"surname": "Moreau"}` and gets (December 2026):

```
Moreau: 51,851 records.
50,276 death records, 1,072 military records, 502 immigration records, 1 census entry.

A sample of 10 (dates and places are blurred):

| Name                 | Record          | Period | Area                |
|----------------------|-----------------|--------|---------------------|
| MOREAU René          | Died for France | 1910s  | Meuse (55)          |
| MOREAU Joseph Henri  | Died for France | 1910s  | Seine-et-Marne (77) |
| MOREAU José Martinho | 1920 census     | 1920s  | São Paulo           |
| …                    |                 |        |                     |
```

## Tools

| Tool | What it does | Arguments |
|---|---|---|
| `search_family_records` | Counts the historical records for a surname by kind of record (death, military, census, immigration, directory), with a preview of up to 10 people (name, kind of record, decade, region) and a link to the full records. | `surname` (required), `given_name`, `country`, `lang` |
| `surname_origin` | Meaning, language of origin and history of a family name. | `surname` (required), `lang` |

Both tools are read-only.

## Connect

<details open>
<summary><b>Claude Code</b></summary>

```bash
claude mcp add --transport http vestigee https://www.vestigee.com/api/mcp
```
</details>

<details>
<summary><b>Claude Desktop / claude.ai</b></summary>

Settings → Connectors → Add custom connector, and paste `https://www.vestigee.com/api/mcp`.

On a version without custom connectors, add this to `claude_desktop_config.json`:

```json
{ "mcpServers": { "vestigee": { "command": "npx", "args": ["-y", "mcp-remote", "https://www.vestigee.com/api/mcp"] } } }
```
</details>

<details>
<summary><b>Cursor</b></summary>

Use the **Install in Cursor** button above, or add to `~/.cursor/mcp.json`:

```json
{ "mcpServers": { "vestigee": { "url": "https://www.vestigee.com/api/mcp" } } }
```
</details>

<details>
<summary><b>VS Code</b></summary>

Use the **Install in VS Code** button above, or add to `.vscode/mcp.json`:

```json
{ "servers": { "vestigee": { "type": "http", "url": "https://www.vestigee.com/api/mcp" } } }
```
</details>

<details>
<summary><b>Windsurf</b></summary>

Add to `~/.codeium/windsurf/mcp_config.json`:

```json
{ "mcpServers": { "vestigee": { "serverUrl": "https://www.vestigee.com/api/mcp" } } }
```
</details>

<details>
<summary><b>Codex</b></summary>

Add to `~/.codex/config.toml`:

```toml
[mcp_servers.vestigee]
url = "https://www.vestigee.com/api/mcp"
```
</details>

<details>
<summary><b>Gemini CLI</b></summary>

Add to `~/.gemini/settings.json`:

```json
{ "mcpServers": { "vestigee": { "httpUrl": "https://www.vestigee.com/api/mcp" } } }
```
</details>

<details>
<summary><b>ChatGPT</b></summary>

With developer mode on, add a custom connector (app) with the URL `https://www.vestigee.com/api/mcp` and no authentication.
</details>

<details>
<summary><b>Any other client, or curl</b></summary>

Point any MCP client that speaks Streamable HTTP at the URL. To try it by hand:

```bash
curl -s https://www.vestigee.com/api/mcp -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"search_family_records","arguments":{"surname":"Moreau"}}}'
```
</details>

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

## Listed on

- [Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers/com.vestigee%2Ffamily-records/versions/latest)
- [Glama](https://glama.ai/mcp/connectors/com.vestigee/family-records): browse the tools and their quality score
- [mcpservers.org](https://mcpservers.org/servers/joinfamilytree/vestigee-mcp)

## About this repository

The server is hosted by [Vestigee](https://www.vestigee.com), a family history platform. This repository holds
its description (`server.json`, published on the [official MCP registry](https://registry.modelcontextprotocol.io))
and this documentation. The data comes from public open-data archives, credited in each answer as their licences
require.

Questions or problems: [open an issue](https://github.com/joinfamilytree/vestigee-mcp/issues).

## License

[MIT](LICENSE)
