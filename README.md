# Civil

Civil connects Claude to SI Civil (Super Intelligence Civil), a civil engineering and civil construction platform built by Applied Ontologies in Queensland, Australia.

SI Civil turns a civil tender into a 3D model with every component priced using regional labour, plant, and material rates, linked to inspection and test plans (ITPs), safe work method statements (SWMS), construction programmes, lots, and contractor payment claims.

## Use it

Add Civil in Claude and connect the bundled Civil connector to your SI Civil account. Once connected, ask Claude about any project you are appointed to, within your project role:

- **Interactive workspaces**: open the 3D civil model, build contractor payment claims by clicking lots, inspect the Gantt programme by work area or work type, review cost estimates, browse quality and safety registers, and start initial tender uploads.
- **Project records**: check project status, pending gates, hold and witness schedules, lot conformance, programme position on any date, risk registers, and project documents.
- **Project updates**: update lot conformance status, toggle lots in a draft contractor payment claim, save initial tender intake details, attach tender files, and draft team comments.

Example questions:

- "Show me the 3D model for my active job and filter to drainage works."
- "What hold points apply to the raised platform ramps?"
- "Open the payment claim view so I can select conformed lots."
- "Where will the programme be on 10 May 2027, and which hold points come up next?"
- "Draft a comment on ITP item K08-08 to check mesh cover before the pour."

What you see follows your appointed role on each project. Commercial figures and payment claims are shown only to roles with commercial access.

## Data

This plugin bundles the Civil remote connector (`mcp.sicivil.com`) and the `get-started` skill. It stores nothing locally. Requests are sent to your SI Civil account hosted in Sydney, Australia (Oracle Cloud Infrastructure) with encrypted backups in the European Union. Audit records of tool calls are kept for 12 months, and your project records are never used to train AI models. Privacy policy, terms, and support links are provided in the listing details.
