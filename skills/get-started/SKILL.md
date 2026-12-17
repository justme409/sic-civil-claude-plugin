---
name: get-started
description: Introduces Civil (SI Civil) and walks a user through signing in, opening interactive 3D models, contractor payment claims, programmes, estimates, quality registers, and uploading initial tender packs in SI Civil. Use when the user mentions Civil, SI Civil or SIC Civil, asks how to connect or sign in, or asks about their civil project's 3D model, payment claims, hold points, ITPs, programme, estimate, lots, SWMS, method statements, risks, feasibility plans, or documents.
---

# Get started with Civil

Civil connects Claude to SI Civil (Super Intelligence Civil). SI Civil builds a civil construction job as a 3D model with every component, prices every component with regional labour, plant, and material rates, and links ITPs, SWMS, construction methods, programme, lots, and contractor payment claims.

## Sign in

1. Connect Civil once. In Claude (web, desktop, or mobile), choose **Connect** on the Civil connector. In Claude Code, run `/mcp`, pick `sic-civil`, and choose **Authenticate**.
2. Sign in at `auth.sicivil.com` with your SI Civil email and password, or choose **Continue with Claude** where enabled, then select **Sign in and allow**.
3. Directors, project managers, and Superintendents also enter a 6-digit code from their authenticator app.

## Interactive in-chat workspaces

- **3D model (`open_3d_model`)**: interactive 3D view with orbit, pan, zoom, work-group and work-area filters, lot inspection, and direct lot status updates.
- **Contractor payment claims (`open_payment_claims`)**: click lots in 3D or the sidebar to build a claim, calculate GST, and print or export CSV invoices.
- **Programme (`open_programme`)**: Gantt chart and breakdown grouped by Work Area or Work Type with critical-path filter.
- **Estimate (`open_estimate`)**: pivot between Work Type and Work Area with Labour, Plant, and regional Materials columns (commercial roles).
- **Quality and safety (`open_quality_safety`)**: browse lots, ITPs, and SWMS and update lot conformance.
- **Initial tender upload (`open_tender_upload`)**: save project intake metadata (`start_tender_upload`), upload files directly from chat (`attach_tender_files`, `upload_project_document`), or open the full-folder upload link.

## Read and action tools

- **Status and lists**: `my_projects`, `list_feasibility_plans`, `project_status`, `whats_waiting`.
- **Documents and search**: `find_documents`, `read_document`, `search_project`.
- **Quality, programme, and risks**: `hold_witness_schedule`, `lot_status`, `programme_position`, `list_risks`.
- **Actions**: `update_lot_status`, `update_payment_claim`, `start_tender_upload`, `attach_tender_files`, `upload_project_document`, `add_comment`.

## How to answer

- Open the matching interactive workspace when the user asks to view, inspect, or edit the 3D model, payment claims, programme, estimate, quality lots, or tender upload.
- Name the document, ITP number, lot number, or milestone each answer comes from.
- Commercial figures and payment claims are shown to roles with commercial access. Report any role refusal as given.
