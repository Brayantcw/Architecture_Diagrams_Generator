# Architecture Diagram Generator

Generate professional cloud architecture diagrams using GitHub Copilot and the [draw.io MCP server](https://www.npmjs.com/package/@drawio/mcp). Produces native draw.io XML with proper AWS/Azure/GCP icons — not basic boxes and arrows.

![draw.io](https://img.shields.io/badge/draw.io-MCP-orange) ![VS Code](https://img.shields.io/badge/VS%20Code-Copilot-blue)

## Prerequisites

- [VS Code](https://code.visualstudio.com/) with [GitHub Copilot](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot) extension
- [Node.js](https://nodejs.org/) (v18+) and npm
- GitHub Copilot Chat (Agent mode)

## Setup

### 1. Clone the repository

```bash
git clone git@github.com:Brayantcw/Architecture_Diagrams_Generator.git
cd Architecture_Diagrams_Generator
```

### 2. Open in VS Code

```bash
code .
```

### 3. Start the draw.io MCP server

The MCP server is pre-configured in [.vscode/mcp.json](.vscode/mcp.json). When you open the workspace:

1. Open the Command Palette (`Cmd+Shift+P` on macOS / `Ctrl+Shift+P` on Windows/Linux)
2. Run **MCP: List Servers**
3. You should see the `drawio` server listed — click **Start** if it isn't running

The server config uses `npx` so no global install is needed:

```json
{
  "servers": {
    "drawio": {
      "type": "stdio",
      "command": "npx",
      "args": ["@drawio/mcp"]
    }
  }
}
```

> **First run:** `npx` will download `@drawio/mcp` automatically. This may take a moment.

### 4. Verify it works

Open Copilot Chat in Agent mode (`Cmd+Shift+I` or click the Copilot icon), then type:

```
Draw a simple S3 bucket connected to a Lambda function
```

A draw.io diagram should open in your browser.

## Usage

### Quick start — just ask Copilot

Open Copilot Chat in **Agent mode** and describe the architecture you want:

```
Generate an AWS architecture diagram with a VPC containing public and private subnets,
an ALB in the public subnet routing to ECS tasks in the private subnet, with an RDS
database and S3 bucket for static assets.
```

Copilot will generate native draw.io XML with proper AWS 4.0 icons and open it in your browser.

### Using the prompt command

This repo includes a reusable prompt at [.github/prompts/generate-architecture.prompt.md](.github/prompts/generate-architecture.prompt.md). Use it in Copilot Chat:

```
/generate-architecture A multi-account AWS Landing Zone with Management, Security,
Shared Services, and Workloads OUs. Include Transit Gateway, centralized logging
to S3, SCPs, and IAM Identity Center for SSO.
```

### Using a reference diagram

Drop an existing `.drawio.xml` file in the repo and reference it:

```
Look at CloudCaaS.drawio.xml and generate a similar diagram for a new project
with 3 EKS clusters behind an NLB.
```

## Examples

### Example 1 — Simple three-tier web app

**Prompt:**
```
Generate an AWS architecture diagram for a three-tier web application:
- CloudFront distribution in front
- ALB in a public subnet
- ECS Fargate tasks in a private subnet
- RDS Aurora in a database subnet
- S3 bucket for static assets
All inside a single VPC in us-east-1.
```

**What you get:** A styled draw.io diagram with grouped VPC/subnet containers, color-coded AWS icons, and orthogonal edge routing.

### Example 2 — Multi-account Landing Zone

**Prompt:**
```
/generate-architecture AWS Landing Zone with:
- Management Account (Organizations, Billing)
- Security OU: Audit Account (Config, Security Hub, GuardDuty) + Log Archive (S3, KMS, Athena)
- Shared Services OU: Network Account (Transit Gateway), Identity (SSO), Tooling (CodePipeline, ECR)
- Workloads OU: Dev, Staging, Prod accounts each with a VPC
- SCPs from Management to all OUs
- Transit Gateway connecting all workload VPCs
- Centralized logging from all accounts to Log Archive
- SSO access from Identity to all workload accounts
```

**What you get:** A full multi-account diagram with proper OU grouping, color-coded edges (SCPs=red dashed, TGW=purple, Logs=green dashed, SSO=red solid), and a legend.

### Example 3 — Serverless event-driven architecture

**Prompt:**
```
Generate a serverless event-driven architecture on AWS:
- API Gateway receiving requests
- Lambda functions processing events
- SQS queue for async processing
- DynamoDB for storage
- SNS for notifications
- S3 for file uploads triggering Lambda via event notifications
- CloudWatch for monitoring
```

### Example 4 — Multi-cloud / hybrid

**Prompt:**
```
Generate a hybrid architecture diagram showing:
- On-premises data center with servers
- AWS VPC connected via Direct Connect
- Azure VNet connected via ExpressRoute
- Shared S3 data lake
```

## How it works

```
You describe architecture ──► Copilot generates draw.io XML ──► MCP server opens it in browser
        (natural language)     (native XML with AWS 4.0 icons)    (app.diagrams.net)
```

The repo contains three layers of Copilot customization:

| File | Purpose |
|------|---------|
| [.github/copilot-instructions.md](.github/copilot-instructions.md) | Always-on instructions — tells Copilot to act as a cloud architect and use draw.io MCP tools |
| [.github/instructions/drawio-style.instructions.md](.github/instructions/drawio-style.instructions.md) | Detailed style guide — AWS icon references, color palettes, edge patterns, layout rules |
| [.github/prompts/generate-architecture.prompt.md](.github/prompts/generate-architecture.prompt.md) | Reusable `/generate-architecture` slash command |

## Tips

- **Be specific** — mention account names, CIDR ranges, service names, and connection types for better diagrams
- **Iterate** — ask Copilot to adjust the diagram ("move the RDS to a separate subnet", "add a WAF in front of the ALB")
- **Edge overlaps?** — ask Copilot to "fix the edge routing so lines don't cross over icons"
- **Save diagrams** — from the draw.io browser tab, use File → Save As to download the `.drawio.xml` file
- **Reference existing diagrams** — point Copilot at a `.drawio.xml` file in the repo as a style reference
- **Prefer XML over Mermaid** — native draw.io XML produces much better-looking diagrams with real cloud icons

## Supported cloud providers

| Provider | Icon library | Status |
|----------|-------------|--------|
| AWS | `mxgraph.aws4.*` | Full support with 30+ service icons |
| Azure | `mxgraph.azure.*` / `mxgraph.mscae.*` | Supported |
| GCP | `mxgraph.gcp2.*` | Supported |

## Troubleshooting

| Issue | Solution |
|-------|----------|
| MCP server won't start | Ensure Node.js v18+ is installed. Run `npx @drawio/mcp --help` in terminal to verify. |
| "Start" button missing | Check that `.vscode/mcp.json` has `"type": "stdio"` |
| Diagram doesn't open | Make sure the MCP server is running (check MCP: List Servers) |
| Icons show as plain boxes | Verify the XML uses `mxgraph.aws4.resourceIcon` shapes — Mermaid output won't have icons |
| Edges crossing over icons | Ask Copilot to "fix edge routing" — or add explicit waypoints in the XML |

## License

MIT
