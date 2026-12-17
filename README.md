# Civil (SI Civil) for Claude

Civil connects Claude to SI Civil (Super Intelligence Civil), the AI system for civil engineering and civil construction. SI Civil prices the tender, writes the management plans, inspection and test plans (ITPs) and SWMS, builds the programme, manages quality, procurement, the weekly look-ahead and material quantities, and runs delivery through to the claims. With Civil, you ask Claude about all of it for the projects you are appointed to, within your role, and draft comments for the team.

Civil is made by Applied Ontologies, Queensland, Australia. Website: https://sicivil.com/

## What is in this plugin

- **The Civil connector** (`.mcp.json`): one remote MCP server, `https://mcp.sicivil.com/mcp`, over Streamable HTTP. It runs on SI Civil's servers.
- **The get-started skill** (`skills/get-started/SKILL.md`): how to sign in, what each tool answers, first questions to try, and how Claude should answer from the tools.

## Install

In Claude Code:

```
/plugin install sic-civil --marketplace justme409/sic-civil-claude-plugin
```

In Claude on the web, desktop or Cowork, add Civil from the connectors directory.

## Sign in

You need an SI Civil login, issued by Applied Ontologies or by your company's director. Email tom@sicivil.com for one.

1. Install the plugin. In Claude Code, run `/mcp`, pick `sic-civil` and choose **Authenticate**. In Claude on the web, desktop or Cowork, choose **Connect** on the Civil connector.
2. Your browser opens the SI Civil sign-in page at `auth.sicivil.com`, which names the application asking for access. Enter your email and password and choose **Sign in and allow**.
3. Directors, project managers and Superintendents also type a 6-digit code from an authenticator app. The first sign-in shows the QR code to set it up.

## Tools

| Tool | What it answers | Reads or writes |
|---|---|---|
| `my_projects` | Your projects and your role on each | Reads |
| `list_feasibility_plans` | Feasibility studies and concept designs separately from active jobs | Reads |
| `open_3d_model` | Interactive 3D civil model right inside chat (orbit, zoom, filter, inspect lots) | Reads (interactive app) |
| `open_payment_claims` | Interactive 3D contractor payment claims with GST and PDF/CSV invoice export | Reads (interactive app, commercial roles) |
| `open_programme` | Interactive Gantt chart and breakdown grouped by Work Area or Work Type | Reads (interactive app) |
| `open_estimate` | Interactive estimate pivoting between Work Type and Work Area with Materials | Reads (interactive app, commercial roles) |
| `open_quality_safety` | Interactive Lots, ITPs, and SWMS workspace | Reads (interactive app) |
| `open_tender_upload` | Interactive initial tender intake and upload workspace | Reads (interactive app) |
| `project_status` | Stage, tender, programme dates, milestones, open items | Reads |
| `whats_waiting` | Gates waiting on the owner, requests, open findings, your draft comments | Reads |
| `search_project` | Every record on the project that matches a phrase | Reads |
| `find_documents` | The project documents with revision and status | Reads |
| `read_document` | One document in full, in parts for long ones | Reads |
| `hold_witness_schedule` | Hold and witness points per ITP, who releases each, the notice | Reads |
| `lot_status` | Lots by status and work type, or the matching lots | Reads |
| `programme_position` | The programme on any date: in progress, starting soon, milestones | Reads |
| `list_risks` | The risk register and its controls | Reads |
| `update_lot_status` | Updates a quality lot status (open, conformed, hold) | Writes |
| `update_payment_claim` | Adds, removes, or toggles lots in a contractor draft claim | Writes (commercial roles) |
| `start_tender_upload` | Saves initial tender intake metadata (project name, region, close date, notes) | Writes |
| `attach_tender_files` | Saves tender files attached directly in chat into the account upload folder | Writes |
| `upload_project_document` | Uploads a single project document or site note directly from chat | Writes |
| `add_comment` | Drafts a comment on a document, lot or ITP item under your name | Writes a draft held by SI Civil |

What you see follows your role on each project. Commercial information, such as the estimate and the bid price, is shown only to the roles that hold it. Approving a hold point, lodging a tender and any change to the project stay with the people who own them in SI Civil.

## Example prompts

- "How is the Jervois Street project going?"
- "What hold points apply to the raised platform ramps?"
- "Where will the programme be on 10 May 2027, and what hold points come up for that work?"
- "Show the method steps and safety controls for the kerb and channel works."
- "Draft a comment on ITP item K08-08: check the cover to the mesh on the pour day."

## Data and privacy

The plugin sends your requests to SI Civil at `mcp.sicivil.com`, with the access token from your sign-in at `auth.sicivil.com`. SI Civil reads the project records you are allowed to see and returns plain-text answers to Claude. It records each sign-in and each tool call (the tool, its arguments and the result) for 12 months for audit and support. The servers are in Sydney, Australia (Oracle Cloud Infrastructure), behind Cloudflare, with encrypted backups held by Hetzner in the European Union. Your project records are never used to train AI models.

- Privacy policy: https://sicivil.com/privacy
- Terms: https://sicivil.com/terms
- Support: https://sicivil.com/support, or email tom@sicivil.com. We aim to reply within two business days, Brisbane time.

## Disconnect

In Claude Code, run `/mcp`, pick `sic-civil` and choose **Clear authentication**, or uninstall the plugin. In Claude, remove Civil in your connector settings. To sign your login out of every application at once, email tom@sicivil.com.
