---
description: "Use when generating draw.io architecture diagrams, cloud infrastructure diagrams, or any visual diagram using the draw.io MCP server. Covers XML style conventions, AWS icon usage, and layout patterns."
applyTo: "**/*.drawio.xml"
---
# Draw.io Architecture Diagram Style Guide

## Output Format
- Always generate native draw.io XML (not Mermaid) for professional diagrams
- Use `open_drawio_xml` MCP tool to render diagrams in the browser
- Use uncompressed XML with `<mxGraphModel>` as the root element
- All IDs must be unique; use descriptive string IDs (e.g., `dev_acct`, `tgw`, `s3_log`)

## Required Structural Cells
Every diagram must include:
```xml
<mxCell id="0" />
<mxCell id="1" parent="0" />
```

## AWS Architecture Style Conventions

### Cloud & Organization Containers
Use `mxgraph.aws4.group` shapes for grouping:
```
shape=mxgraph.aws4.group;grIcon=mxgraph.aws4.group_aws_cloud_alt  → AWS Cloud
shape=mxgraph.aws4.group;grIcon=mxgraph.aws4.group_account        → Account
shape=mxgraph.aws4.group;grIcon=mxgraph.aws4.group_vpc            → VPC
shape=mxgraph.aws4.group;grIcon=mxgraph.aws4.group_security_group → Subnet/SG
shape=mxgraph.aws4.group;grIcon=mxgraph.aws4.group_on_premise     → On-Premises
```

### Container Styling
- Organization/Cloud: `strokeColor=#232F3E;fillColor=none;fontColor=#232F3E`
- Account groups: `strokeColor=#CD2264;fillColor=none;fontColor=#CD2264`
- VPC: `strokeColor=#3333FF;fillColor=none;fontColor=#3333FF;strokeWidth=2`
- Public subnets: `strokeColor=#82b366;fillColor=#d5e8d4`
- Private subnets: `strokeColor=#147EBA;fillColor=#E6F2F8;fontColor=#147EBA`
- Security groups: `strokeColor=#DD3522;fillColor=none;fontColor=#DD3522`

### AWS Service Icons
Use `mxgraph.aws4.resourceIcon` with `resIcon` for service icons:
```
resIcon=mxgraph.aws4.s3                          → S3
resIcon=mxgraph.aws4.vpc                         → VPC
resIcon=mxgraph.aws4.transit_gateway             → Transit Gateway
resIcon=mxgraph.aws4.route_53                    → Route 53
resIcon=mxgraph.aws4.kms                         → KMS
resIcon=mxgraph.aws4.security_hub                → Security Hub
resIcon=mxgraph.aws4.guardduty                   → GuardDuty
resIcon=mxgraph.aws4.cloudtrail                  → CloudTrail
resIcon=mxgraph.aws4.config                      → AWS Config
resIcon=mxgraph.aws4.athena                      → Athena
resIcon=mxgraph.aws4.identity_and_access_management → IAM / Identity Center
resIcon=mxgraph.aws4.organizations               → Organizations
resIcon=mxgraph.aws4.management_console          → Management Console
resIcon=mxgraph.aws4.codepipeline                → CodePipeline
resIcon=mxgraph.aws4.ecr                         → ECR
resIcon=mxgraph.aws4.eks                         → EKS
resIcon=mxgraph.aws4.cost_explorer               → Cost Explorer / Billing
resIcon=mxgraph.aws4.application_load_balancer   → ALB
resIcon=mxgraph.aws4.network_load_balancer       → NLB
resIcon=mxgraph.aws4.cloudfront                  → CloudFront
resIcon=mxgraph.aws4.waf                         → WAF
resIcon=mxgraph.aws4.lambda                      → Lambda
resIcon=mxgraph.aws4.rds                         → RDS
resIcon=mxgraph.aws4.dynamodb                    → DynamoDB
resIcon=mxgraph.aws4.sqs                         → SQS
resIcon=mxgraph.aws4.sns                         → SNS
resIcon=mxgraph.aws4.cloudwatch_2                → CloudWatch
```

### AWS Color Palette by Category
- **Compute** (orange): `fillColor=#ED7100`
- **Storage** (green): `fillColor=#277116`
- **Database** (blue): `fillColor=#C925D1`
- **Networking** (purple): `fillColor=#8C4FFF`
- **Security** (red): `fillColor=#DD344C`
- **Management** (pink): `fillColor=#E7157B`
- **Developer Tools** (dark red): `fillColor=#C7131F`

### Icon Standard Style
```
sketch=0;outlineConnect=0;fontColor=#232F3E;strokeColor=#ffffff;dashed=0;
verticalLabelPosition=bottom;verticalAlign=top;align=center;html=1;
fontSize=11;fontStyle=0;aspect=fixed;shape=mxgraph.aws4.resourceIcon;
```
Default icon size: `width="50" height="50"` (use 60x60 for primary/prominent services)

## Edge / Connection Styles

### Standard Patterns
- **SCPs/Policy**: `strokeColor=#DD3522;strokeWidth=2;dashed=1` (red dashed)
- **Network/TGW**: `strokeColor=#8C4FFF;strokeWidth=2` (purple solid)
- **Logging**: `strokeColor=#277116;strokeWidth=1;dashed=1` (green dashed)
- **SSO/Auth**: `strokeColor=#DD344C;strokeWidth=2` (red solid)
- **Data flow**: `strokeColor=#0066CC;strokeWidth=2` (blue solid)
- **General**: `strokeColor=#232F3E;strokeWidth=1` (dark gray)

### Edge Configuration
Always use orthogonal routing for clean diagrams:
```
edgeStyle=orthogonalEdgeStyle;rounded=1;orthogonalLoop=1;jettySize=auto;html=1;
```

### Edge Routing Best Practices — Avoiding Overlaps
Edges MUST NOT cross over icons, labels, or other text. Follow these rules:

1. **Leave a routing corridor**: Add at least 80-100px of vertical space between rows of containers so edges have room to route without crossing icons
2. **Use explicit waypoints** when auto-routing causes overlaps. Add `<Array as="points">` with `<mxPoint>` entries to force edges through specific coordinates:
   ```xml
   <mxCell edge="1" ...>
     <mxGeometry relative="1" as="geometry">
       <Array as="points">
         <mxPoint x="260" y="610" />
         <mxPoint x="580" y="610" />
       </Array>
     </mxGeometry>
   </mxCell>
   ```
3. **Separate edge corridors by type**: Route different connection types at different Y levels within the corridor (e.g., TGW at y=610, Logs at y=630, SSO at y=650) so they don't overlap each other
4. **Choose entry/exit points carefully**: Use specific `exitX`, `exitY`, `entryX`, `entryY` values to start/end edges at container edges that are closest to the target, minimizing diagonal traversal
5. **Never route through icons**: If an edge's natural path crosses an icon, add a waypoint to detour around it (go below or above the icon's bounding box + 20px clearance)
6. **Edge labels should sit on clear segments**: Place edge labels on horizontal or vertical segments that don't overlap with any container or icon

## Layout Guidelines
- Use `parent="1"` for all diagram elements
- Containers use `verticalAlign=top;align=left;spacingLeft=30` for label positioning
- Leave 20-40px padding inside containers
- Space icons 80-100px apart within containers
- Leave 80-100px vertical gap between container rows for edge routing corridors
- Use HTML labels with `html=1` — escape with `&lt;`, `&gt;`, `&amp;`
- Add a title cell at the top with font-size 22px

## Multi-Cloud Support
For Azure or GCP diagrams, use the corresponding shape libraries:
- Azure: `mxgraph.azure.*` or `mxgraph.mscae.*`
- GCP: `mxgraph.gcp2.*`
Follow the same container/edge patterns but with provider-appropriate colors.
