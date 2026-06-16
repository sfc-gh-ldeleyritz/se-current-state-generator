---
name: current-state-generator
version: "1.0"
allowed-tools: [read, write, edit, glob, grep, task, web_fetch]
description: "Generate current-state architecture diagrams from customer discovery transcripts. Use when: analyzing customer conversations, creating as-is architecture diagrams, preparing discovery summaries. Triggers: current state, architecture diagram, discovery transcript, as-is architecture."
---

# Current State Architecture Generator

Generate precise, evidence-based current-state architecture diagrams from customer discovery conversations, grounded in data engineering best practices.

## CUSTOMER-FACING SIMPLICITY RULES (MANDATORY)

These diagrams are used live in discovery calls and shared with customers. They must be simple, certain, and direct.

**DO:**
- Show only systems you are CERTAIN the customer has
- Mark anything unconfirmed as "TBD" inside a dashed gray box (label format: "<thing> — TBD")
- Keep node labels to the system name only (e.g. "BigQuery", "PostgreSQL (RDS)")
- Use a single-line, plain "Working draft for discovery" subtitle. Nothing more.
- Keep pain points as plain bullets in customer language

**DO NOT:**
- Reference Gong calls, transcripts, workshops, Granola, Slack, or any internal source ("from Gong evidence", "per workshop", "Huss said", etc.) ANYWHERE in the diagram
- Add granular subtext under node labels (no "transforms on BigQuery", no "system of record — OLTP", no "~6k MAU", no quoted JD lines, no cadences like "15-min")
- Include cost figures, token counts, or any internal-only metrics on the diagram
- Include attributed quotes
- Speculate about systems with phrases like "likely", "probably", "assumed" on the diagram itself — those go in the Open Questions section only
- Add multiple subtitle lines, source citations, or evidence annotations on the canvas

The detailed evidence map, FoDE assessment, and inferred pain points stay in the chat output — NOT on the SVG. The SVG is the customer-facing artefact and must look like a clean, confident working draft.

## LANE STRUCTURE (DEFAULT)

The default 4-lane structure for customer-facing discovery diagrams:

1. **SOURCES** — people, apps, third-party feeds (where data is born)
2. **OPERATIONAL TIER** — the systems of record running the customer's product (typically OLTP DB + search index + object store)
3. **ANALYTICS & SHARING** — integration tools + downstream stores (Airbyte/Fivetran/Kafka + warehouse + lakehouse + sharing layer). Visually subdivide this lane into "Integration Tools" on the left and "Analytics & Sharing Stores" on the right with small section labels.
4. **CONSUMPTION** — apps, AI features, customer-facing data products, internal analytics

**Why this structure:**
- It tells the OLTP → OLAP story which is where most consolidation conversations live
- It puts the operational system of record clearly BEFORE integration tools — so the customer sees their replication burden as a seam, not a feature
- It separates "where data lives operationally" from "where data lives for analytics" — the most common architectural fault line

**Rules:**
- The operational system of record (Postgres, MySQL, Mongo, etc.) ALWAYS goes in the Operational Tier lane, never in "Sources" and never lumped into general "Storage"
- Search indexes (Elasticsearch, Algolia, Typesense) sit alongside the OLTP DB in the Operational Tier — they index it
- Object stores used for product assets (S3 holding PDFs the app serves) go in the Operational Tier
- Object stores used as analytics landing (GCS holding raw analytics data) go in Analytics & Sharing
- Replication tools (Airbyte, Fivetran, Snowpipe, debezium) sit at the LEFT edge of the Analytics & Sharing lane, immediately after the Operational Tier — making the source-to-target flow a clean horizontal arrow

**When this 4-lane structure does NOT fit:**
- Pure analytics-only customers (no transactional product) → drop Lane 2, expand others
- Pure operational customers (no analytics) → drop Lane 3
- Heavy real-time / event-driven (Kafka-centric) → may need a 5th "streaming" lane

## ARROW CONSOLIDATION RULES (MANDATORY)

Discovery diagrams die from too many arrows. Apply these rules in order, every time:

### 1. Bus the inputs
If 3+ sources feed the same destination, draw ONE arrow from a vertical bus to the destination — not N individual arrows.
Example: Editorial + Belfast Ops + App events → bundle into a vertical line in the gap between lanes → ONE arrow into PostgreSQL.

### 2. Bus the outputs
If one source feeds 2+ downstream tools/destinations, drop a vertical bus on the source's lane and tap each destination from the bus with short horizontal arrows.
Example: PostgreSQL → bus → tap Airbyte + tap Snowpipe (2 short arrows from the bus, not 2 paths from Postgres).

### 3. Bracket the fan-outs
If one node fans out to 3+ peers (typical for AI providers, BI tools), use one arrow + horizontal bracket + short ticks — not N diagonal arrows.
Pattern: vertical line down → horizontal bracket → 3 short ticks into each peer.

### 4. Drop redundant reads
If a consumption layer reads from 2-3 storage systems, draw only ONE arrow (pick the most representative storage system). The rest is implied by adjacency — discuss verbally.
Example: 9fin.com app reads from Postgres + Elasticsearch + S3 → draw only Elasticsearch → app.

### 5. Drop directional duplicates
Never draw both A → B and B → A. Pick the dominant direction (usually "writes to") and use a single arrow.
Example: dbt ↔ BigQuery → just dbt → BigQuery.

### 6. Drop product-surface arrows
A "product" or "data product" node (e.g. "Feeds & API", "Internal analytics") doesn't need an explicit arrow if its source is obvious from layout adjacency. Place it next to its source, drop the arrow.

### 7. Orthogonal routing only
Every arrow uses 90° bends. No diagonals. Use `<line>` for straight runs and `<path d="M ... L ... L ...">` for L-shaped or U-shaped paths. Diagonals look like spaghetti at 1920×1080.

### 8. Align nodes for straight shots
Before drawing arrows, re-position nodes so the most common flows are straight horizontal lines. Move the node, not the arrow.
Example: place Elasticsearch ABOVE Postgres if Postgres → Elasticsearch is a key flow → short upward arrow within the lane.

### 9. Route long flows on the perimeter
For arrows that need to cross the whole canvas, route them along the top, bottom, or right edges of the swimlanes — never through the middle of other content.

### 10. Target ≤ 12 arrows total
If you have more than 12, you haven't applied rules 1-6 hard enough. Go back and bus more, drop more, bracket more.

**Self-check before saving:** Count arrows. If > 12, re-consolidate. If any arrow crosses another, re-route or drop.

## Overview

This skill transforms customer discovery transcripts into:
1. **Mermaid diagram** of their current architecture
2. **Flow explanation** of how data moves end-to-end
3. **Pain points** (observed and inferred)
4. **Senior POV** grounded in "Fundamentals of Data Engineering" principles
5. **Image generation spec** for polished Lucidchart-style rendering
6. **SVG architecture diagram** — Snowflake-branded, 1920x1080 for Google Slides

## Reference Book

This skill uses `fundamentals-of-data-engineering.pdf` as its knowledge base.

**Key sections to reference:**
- **Chapter 2**: Data Engineering Lifecycle + "undercurrents" (security, data management, DataOps, data architecture, orchestration, software engineering)
- **Chapter 3**: "Designing Good Data Architecture" + the 9 Principles of Good Data Architecture

When applying a principle, cite it as: `(FoDE Ch. X, principle name)`

## Workflow

### Step 1: Gather Inputs

**Required:**
- Customer discovery transcript (paste full conversation)

**Optional:**
- Company name
- Detail level: low | medium | high (default: high)
- Max nodes: 80 (default), hard limit 120

### Step 2: Extract Architecture Facts

Identify systems by layer:
| Layer | Examples |
|-------|----------|
| Sources | CRM, ERP, APIs, databases, SaaS apps |
| Ingestion/Transport | Kafka, Fivetran, Airbyte, custom ETL |
| Landing/Storage | Data lake, S3, Azure Blob, on-prem |
| Transform/Compute | Spark, dbt, Python, stored procs |
| Orchestration | Airflow, Prefect, cron, manual |
| Governance/Security | Access controls, encryption, lineage |
| Serving/Consumption | BI tools, dashboards, APIs, ML |
| Observability | Monitoring, alerting, logging |

**Capture for each data flow:**
- Protocol (API/JDBC/SFTP)
- Cadence (real-time/hourly/daily)
- Format (JSON/CSV/Parquet)
- Hosting (on-prem/cloud/provider)

**Evidence rule:** If uncertain, mark as `TBD` and create an Open Question.

### Step 3: Create Architecture Fact Sheet

Normalize into nodes and edges:

**Nodes:**
- id, label, category/layer
- owner (customer/vendor)
- hosting (if known)
- evidence snippet from transcript

**Edges:**
- from, to, verb (ingest/replicate/query)
- protocol/cadence/format labels
- evidence snippet

### Step 4: Generate Mermaid Diagram

Use subgraphs for each layer in order:
1. Sources
2. Ingestion & Transport
3. Landing / Storage
4. Transform / Compute
5. Serving / Consumption
6. Governance & Security
7. Orchestration & Observability

**Mermaid conventions:**
- Concise node IDs: `s1, i1, st1, t1, c1, g1, o1`
- Short but explicit labels: `"PostgreSQL (on-prem)"`, `"Kafka event bus"`
- Edge labels MUST include: cadence/protocol/format
  - Example: `"API pull, hourly, JSON"`
  - Example: `"JDBC, daily"`
- Left-to-right flow
- If layer not mentioned: include subgraph with `"Not mentioned (TBD)"` node

### Step 5: Explain the Flow

Write numbered step-by-step walkthrough:
1. What triggers ingestion?
2. Where does data land first?
3. How do transformations happen (batch vs streaming)?
4. How do results reach consumers?
5. Where does governance/monitoring happen (or what's missing)?

### Step 6: Identify Pain Points

**Observed** (directly from transcript):
- Quote or paraphrase the issue

**Inferred** (logically implied, clearly labeled):
- Justify why this is likely a problem

Categories to consider:
- Reliability/fragility
- Manual steps
- Scalability bottlenecks
- Tight coupling
- Latency mismatch
- Data quality gaps
- Lineage blind spots
- Access control gaps
- Cost opacity
- Environment drift

### Step 7: Senior POV (FoDE-Grounded)

#### A) Undercurrents Assessment (FoDE Ch.2)

Evaluate against the six undercurrents:
- Security
- Data Management
- DataOps
- Orchestration
- Software Engineering
- Architecture

#### B) Nine Principles Assessment (FoDE Ch.3)

For each principle, provide:
- **Score**: Strong / Mixed / Weak / Unknown
- **Justification**: 1-3 sentences referencing transcript facts
- **Probe question**: What to ask next

| Principle | Score | Justification | Probe |
|-----------|-------|---------------|-------|
| 1. Choose common components wisely | | | |
| 2. Plan for failure | | | |
| 3. Architect for scalability | | | |
| 4. Architecture is leadership | | | |
| 5. Always be architecting | | | |
| 6. Build loosely coupled systems | | | |
| 7. Make reversible decisions | | | |
| 8. Prioritize security | | | |
| 9. Embrace FinOps | | | |

### Step 8: Generate Image Spec

Produce a rendering spec for image generation:

**Layout:**
- Left-to-right swimlanes
- Vertical zones with headers (Sources → Ingestion → Storage → Consumption)
- Zones enclosed with subtle dashed borders

**Visual style:**
- Rounded rectangles, thin neutral borders
- White background, light gray containers
- Simple sans-serif font
- Real tooling logos (Salesforce, MySQL, Power BI, etc.)

**Connections:**
- Straight or right-angle arrows
- Clear arrowheads
- Edge labels where meaningful

**Forbidden:**
- No Snowflake branding
- No title text
- No emojis
- No marketing language

## Output Format

Return exactly these sections:

### SECTION 1 — Mermaid (CURRENT STATE)
```mermaid
{MERMAID_CODE}
```

### SECTION 2 — Architecture Flow Explanation
Numbered steps, end-to-end.

### SECTION 3 — Pain Points
- **Observed**: (from transcript)
- **Inferred**: (marked + justified)

### SECTION 4 — Senior POV (FoDE-grounded)
- A) Undercurrents assessment
- B) Nine principles assessment with scores

### SECTION 5 — Evidence Map
| Diagram Element | Transcript Evidence | Confidence |
|-----------------|---------------------|------------|
| ... | ... | High/Med/Low |

### SECTION 6 — Assumptions & Open Questions
- Assumptions (bullets, minimal)
- Open Questions (numbered, max 8)

### SECTION 7 — Image Generation Prompt
Copy-paste ready prompt for image generation.

### SECTION 8 — SVG Architecture Diagram
Snowflake-branded SVG file (1920x1080) saved to disk.
Ask user for filename (default: `current_state_architecture.svg`).

## Quality Checks

Before finalizing, verify:
- [ ] Mermaid compiles (no syntax errors)
- [ ] LTR flow enforced
- [ ] Every node/edge has evidence OR marked TBD + open question
- [ ] No vendor/tool hallucinations
- [ ] Pain points distinguish Observed vs Inferred
- [ ] FoDE POV references principles correctly
- [ ] No future-state or Snowflake recommendations (unless asked)
- [ ] SVG renders correctly at 1920x1080
- [ ] All SVG nodes match the Mermaid diagram nodes
- [ ] Flow lines use straight `<line>` elements (no bezier curves)

## Non-Negotiables

1. **CURRENT STATE ONLY** - Do NOT propose future state unless explicitly asked
2. **Evidence-based** - No "typical" tools unless transcript confirms
3. **TBD over guessing** - If detail missing, mark TBD and add Open Question
4. **Valid Mermaid** - Must render without syntax errors
5. **Left-to-right flow** - Always LTR architecture

### Step 9: Generate SVG Architecture Diagram

After generating all other sections, produce a Snowflake-branded SVG diagram using the extracted architecture facts.

**CRITICAL: Use 1920x1080 (16:9) for Google Slides compatibility.**

#### Snowflake Brand Colors

```
PRIMARY:
- Snowflake Blue: #29B5E8 (core brand — headers, key elements)
- Mid Blue: #11567F (contrasting blue — depth)
- Midnight: #000000 (text)

SECONDARY:
- Star Blue: #71D3DC (accent — data flow lines)
- Valencia Orange: #FF9F36 (accent — pain points, warnings)
- Purple Moon: #7D44CF (accent — integrations)
- First Light: #D45B90 (accent — highlights)
- Windy City: #8A999E (neutral — backgrounds)

TERTIARY:
- Iceberg: #003545 (headers)
- Winter: #24323D (dark backgrounds)
```

#### SVG Structure

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1920 1080">
  <defs>
    <style>
      .swimlane { fill: #F5F7F9; stroke: #E0E5EA; stroke-width: 1; }
      .swimlane-header { fill: #11567F; }
      .header-text { fill: white; font-family: 'Lato', Arial, sans-serif; font-weight: 700; font-size: 16px; text-anchor: middle; }
      .node { fill: white; stroke: #29B5E8; stroke-width: 2; rx: 6; }
      .node-text { fill: #24323D; font-family: 'Lato', Arial, sans-serif; font-size: 13px; text-anchor: middle; dominant-baseline: middle; }
      .node-subtext { fill: #8A999E; font-family: 'Lato', Arial, sans-serif; font-size: 10px; text-anchor: middle; dominant-baseline: middle; }
      .pain-point { fill: #FFF5F0; stroke: #FF9F36; stroke-width: 2; rx: 6; stroke-dasharray: 5,3; }
      .pain-text { fill: #B35500; font-family: 'Lato', Arial, sans-serif; font-size: 11px; text-anchor: middle; dominant-baseline: middle; }
      .flow-line { stroke: #71D3DC; stroke-width: 2; fill: none; marker-end: url(#arrowhead); }
      .flow-line-dashed { stroke: #8A999E; stroke-width: 1.5; fill: none; stroke-dasharray: 4,4; marker-end: url(#arrowhead-gray); }
      .unknown-node { fill: #F8F8F8; stroke: #8A999E; stroke-width: 1; stroke-dasharray: 4,4; rx: 6; }
      .silo-node { fill: #FFF5F0; stroke: #FF9F36; stroke-width: 2; rx: 6; }
      .title-text { fill: #003545; font-family: 'Lato', Arial, sans-serif; font-weight: 700; font-size: 24px; }
      .subtitle-text { fill: #8A999E; font-family: 'Lato', Arial, sans-serif; font-size: 14px; }
      .section-label { fill: #11567F; font-family: 'Lato', Arial, sans-serif; font-weight: 600; font-size: 11px; }
      .legend-text { fill: #24323D; font-family: 'Lato', Arial, sans-serif; font-size: 11px; }
    </style>
    <marker id="arrowhead" markerWidth="10" markerHeight="7" refX="9" refY="3.5" orient="auto">
      <polygon points="0 0, 10 3.5, 0 7" fill="#71D3DC"/>
    </marker>
    <marker id="arrowhead-gray" markerWidth="10" markerHeight="7" refX="9" refY="3.5" orient="auto">
      <polygon points="0 0, 10 3.5, 0 7" fill="#8A999E"/>
    </marker>
  </defs>
  
  <rect width="1920" height="1080" fill="white"/>
  
  <!-- Title area -->
  <!-- Swimlanes (4 columns) -->
  <!-- Legend (bottom-left) -->
  <!-- Pain points banner (bottom-right) -->
</svg>
```

#### Layout Rules (1920x1080)

Map the architecture layers into 4 swimlanes:

| Lane | Content | X Position | Width | Header Color |
|------|---------|------------|-------|--------------|
| Data Sources | Sources layer | 40 | 420 | #11567F |
| Data Integration | Ingestion/Transport + Orchestration | 500 | 420 | #11567F |
| Data Storage/Platform | Landing/Storage + Transform/Compute | 960 | 420 | #11567F |
| Data Consumption | Serving/Consumption + Governance | 1420 | 460 | #11567F |

#### Node Positioning
- Nodes: 55px height, lane-width - 40px width
- Vertical spacing: 70px between nodes
- Start nodes at y=175 within each lane (after header)
- Use section labels (e.g., "CORE SAAS PRODUCTS", "BUSINESS SYSTEMS") to group nodes within lanes
- Pain points: Consolidated banner at bottom (y=895), not individual boxes per lane

#### Node Styling by Type
- **Active system**: `.node` (white fill, blue border)
- **Pain point / manual process**: `.silo-node` (orange-tinted fill, orange border)
- **Unknown / TBD**: `.unknown-node` (gray dashed border)

#### Flow Lines — IMPORTANT
- **Use straight diagonal lines** (`<line>`) NOT curved bezier paths (`<path>`)
- Curved paths cross over each other and look messy
- Connect from right edge of source node to left edge of target node
- Example: `<line x1="440" y1="442" x2="518" y2="202" class="flow-line"/>`
- Use `.flow-line` for automated flows, `.flow-line-dashed` for manual/fragmented flows

#### Legend (bottom-left)
- Position at bottom-left (transform="translate(40, 895)")
- Use a wide box (600px minimum) to fit all elements
- Layout in 2 rows:
  - Row 1: Box types (Active system, Pain point/Manual, Gap/Unknown)
  - Row 2: Flow line types (Automated flow, Manual/Fragmented flow)
- Ensure proper spacing between elements (180px between items)

```svg
<g id="legend" transform="translate(40, 895)">
  <rect x="0" y="0" width="600" height="75" fill="white" stroke="#E0E5EA" stroke-width="1" rx="6"/>
  <text x="20" y="22" class="section-label">LEGEND</text>
  <rect x="20" y="35" width="35" height="16" class="node"/>
  <text x="65" y="47" class="legend-text">Active system</text>
  <rect x="200" y="35" width="35" height="16" class="silo-node"/>
  <text x="245" y="47" class="legend-text">Pain point / Manual</text>
  <rect x="410" y="35" width="35" height="16" class="unknown-node"/>
  <text x="455" y="47" class="legend-text">Gap / Unknown</text>
  <line x1="20" y1="62" x2="53" y2="62" class="flow-line"/>
  <text x="65" y="66" class="legend-text">Automated flow</text>
  <line x1="200" y1="62" x2="233" y2="62" class="flow-line-dashed"/>
  <text x="245" y="66" class="legend-text">Manual / Fragmented flow</text>
</g>
```

#### Pain Points Banner (bottom-right)
- Position at y=895, spanning from x=680 to right edge
- Orange-tinted background with key pain points listed
- Max 4 pain points displayed (prioritize Critical/High)

#### SVG File Output

Ask user for output filename (default: `current_state_architecture.svg`)

Write the SVG file and confirm:
```
SVG architecture diagram saved to: [filename]

Components visualized:
- [X] data sources
- [X] integration tools
- [X] storage platforms
- [X] consumption layers
- [X] pain points highlighted
```

The SVG must contain exactly the same systems/tools as the Mermaid diagram — do not add or remove nodes.

## Example Trigger Phrases

- "Generate current state from this discovery call"
- "Create an as-is architecture diagram"
- "Analyze this transcript and show me their architecture"
- "What does their current data stack look like?"
