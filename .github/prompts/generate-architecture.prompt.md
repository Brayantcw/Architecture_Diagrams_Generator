---
description: "Generate a professional cloud architecture diagram using draw.io native XML with AWS/Azure/GCP icons"
argument-hint: "Describe the architecture you want to diagram..."
agent: "agent"
---
Generate a professional architecture diagram using the draw.io MCP server with native XML format.

Follow the style guide in [drawio-style.instructions.md](../instructions/drawio-style.instructions.md).

## Process

1. Analyze the architecture description provided by the user
2. Identify all components: cloud providers, accounts, VPCs, subnets, services, connections
3. Plan the layout with proper grouping (organization → OUs → accounts → VPCs → subnets → services)
4. Generate native draw.io XML using:
   - AWS 4.0 icon shapes (`mxgraph.aws4.*`) for AWS services
   - Group containers for logical boundaries (cloud, account, VPC, subnet)
   - Color-coded orthogonal edges for different connection types
   - Descriptive string IDs for all elements
   - HTML labels with bold service names and smaller detail text
5. Open the diagram using the `open_drawio_xml` MCP tool

## Requirements

- Use proper AWS/cloud provider icons — not plain rectangles
- Group related services inside their logical containers
- Color-code edges by type (network=purple, security=red, logging=green, data=blue)
- Include a title at the top of the diagram
- Add CIDR ranges, account names, and service details in labels
- Ensure orthogonal edge routing for clean professional look
