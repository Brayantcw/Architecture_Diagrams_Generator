---
description: "How to call draw.io MCP server tools. Read this BEFORE generating any diagram."
applyTo: "**"
---
# Draw.io MCP Server Tools

## Important: Skip tool_search
The draw.io MCP tools are NOT discoverable via `tool_search`. Call them directly by name.

## Available Tools
| Tool | Purpose |
|------|---------|
| `mcp_drawio_open_drawio_xml` | Open a diagram from draw.io XML |
| `mcp_drawio_open_drawio_mermaid` | Open a diagram from Mermaid markup |
| `mcp_drawio_open_drawio_csv` | Open a diagram from CSV data |

## Parameter Name
All three tools use `content` as their parameter name:
```
mcp_drawio_open_drawio_xml(content="<mxGraphModel>...</mxGraphModel>")
mcp_drawio_open_drawio_mermaid(content="graph LR; A-->B")
mcp_drawio_open_drawio_csv(content="...")
```

## Workflow
1. Read `drawio-style.instructions.md` for XML style conventions and AWS icon references
2. Generate the diagram XML following those conventions
3. Call `mcp_drawio_open_drawio_xml` with the `content` parameter — do NOT use tool_search first
4. The diagram opens in the user's default browser via diagrams.net

## Prerequisites
- The MCP server is configured in `.vscode/mcp.json` (already included in this repo)
- Requires `npx` (Node.js) to be available on the machine
- The `@drawio/mcp` package is fetched automatically by npx
