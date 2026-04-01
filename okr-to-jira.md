---
name: okr-to-jira
description: Create Jira Objective, Key Result, and Epic tickets from a Google Docs OKR document
---

Create Jira Objective, Key Result, and Epic tickets from a Google Docs OKR document.

## Trigger
User provides a Google Doc URL/ID containing OKRs, or uses this skill with a doc URL as the argument.

## Steps

### 1. Read the OKR Document
- Use `mcp__google-workspace__gdocs_read` with `sections_only: true` to get the heading structure
- Parse the document title to extract the quarter and year for labels (e.g. "Q2 2026" → label `Q2,2026`)
- Then read the full document content to get activities under each KR

### 2. Parse the OKR Structure
Extract the hierarchy from the document headings:
- **Objectives**: H1 headings starting with "O" followed by a number (e.g. "O1:", "O2:")
- **Key Results**: H2 headings starting with "KR" (e.g. "KR1.1:", "KR6.3:")
- **Activities**: Bullet points or H2 headings under each KR that describe work items

Skip sections like "Discussion Topics", "Leadership OKR Summary", "Staffing allocation", "Appendix", "Deferred KRs", "Graveyard", "Below the line", "BELOW THE LINE", "RTB/KTLO", and any non-OKR content.

### 3. Ask Which KRs to Create
Use `AskUserQuestion` with `multiSelect: true` to present the KRs grouped by Objective. Show each KR with its full text so the user can pick which ones to create in Jira.

Since AskUserQuestion supports max 4 options, batch the KRs across multiple questions if needed — one question per Objective or group of KRs.

### 4. Ask Which Team to Assign
Use `AskUserQuestion` to ask which team to assign. Options:
- **Commercial Fleets** — team ID: `02b3e333-28c7-49b7-80a4-ab7bcbf850e6`
- **Tag Max** — team ID: `faf1819b-1d8d-412d-a9f5-1ffb559ad2ac`
- **Other** — let the user type in a team name/ID

### 5. Create Jira Tickets
For each selected KR, create tickets in this order using `mcp__atlassian__jira_create_issue`:

**CRITICAL: Every ticket must be linked in the parent/child hierarchy. The Jira hierarchy is Objective (level 3) → Key Result (level 2) → Epic (level 1). The `parent` field in `additional_fields` establishes this relationship. Never create a KR without a parent Objective, or an Epic without a parent KR.**

#### a) Create or reuse the Objective
- Search Jira: `project = CTC AND issuetype = Objective AND summary ~ "O#:" AND labels = "<QUARTER>,<YEAR>"` (using the objective number and the quarter label to avoid matching prior quarters)
- If found, reuse the existing key as the parent for KRs
- If not found, create:
  - **Project**: `CTC`
  - **Issue type**: `Objective`
  - **Summary**: The full Objective text (e.g. "O1: Develop & Launch CMT's First Two Gig Delivery Products by 6/30/2026")
  - **Description**: The exact Objective text as written in the Google Doc (the full O# line)
  - **additional_fields**: See "Standard Fields" below

#### b) Create or reuse the Key Result (parent = Objective)
- Search Jira: `project = CTC AND issuetype = "Key Result" AND summary ~ "KR#.#:" AND labels = "<QUARTER>,<YEAR>"` (using the KR number and quarter label to avoid matching prior quarters)
- If found, reuse the existing key as the parent for Epics
- If not found, create:
  - **Project**: `CTC`
  - **Issue type**: `Key Result`
  - **Summary**: The full KR text (e.g. "KR1.1: Secure formal sign-off from DoorDash on the Feb-Mar 2026 baseline hard brakes by 5/1/2026")
  - **Description**: The exact KR text as written in the Google Doc (the full KR#.# line)
  - **additional_fields**: Standard Fields + `{"parent": "<OBJECTIVE_KEY>"}` — the Objective key from step (a)

#### c) Create Epics for Each Activity (parent = Key Result)
- Search Jira: `project = CTC AND issuetype = Epic AND parent = <KEY_RESULT_KEY>` and check for matching summary
- If found, skip (don't create duplicate)
- If not found, create:
  - **Project**: `CTC`
  - **Issue type**: `Epic`
  - **Summary**: The activity text (cleaned up, no trailing `|` or owner names)
  - **Description**: A relevant description of the activity — write a concise summary that provides context for what needs to be done
  - **additional_fields**: Standard Fields + `{"parent": "<KEY_RESULT_KEY>"}` — the Key Result key from step (b)

### Standard Fields (applied to ALL tickets)
```json
{
  "priority": {"name": "Medium"},
  "labels": ["<QUARTER>,<YEAR>"],
  "customfield_11822": {"value": "Planned \u2013 Product & Engineering"},
  "customfield_14640": {"value": "VTrack Code Workflow"},
  "customfield_12082": {"value": "Commercial & Gig"},
  "customfield_11200": "<TEAM_ID>"
}
```

Where `<TEAM_ID>` is the team ID selected in step 4.

### 6. Report Results
After creating all tickets, output a summary table:
| Type | Key | Summary | Parent |
|------|-----|---------|--------|
| Objective | CTC-XXXX | O1: ... | — |
| Key Result | CTC-XXXX | KR1.1: ... | CTC-XXXX |
| Epic | CTC-XXXX | Activity text... | CTC-XXXX |

## Important Notes
- Always create Objectives before their Key Results, and Key Results before their Epics — you need the parent ticket key
- **Duplicate detection**: Before creating any ticket (Objective, Key Result, or Epic), search Jira first using `mcp__atlassian__jira_search` with a JQL query matching the summary text in project CTC. If a match exists, reuse it instead of creating a duplicate. For KRs, search by KR number prefix (e.g. `summary ~ "KR1.1"`).
- Clean up activity text: remove trailing `|`, pipe-separated owner names, and extra whitespace
- The quarter/year label format is `Q#,YYYY` (e.g. `Q2,2026`) — derive from the document title

### Due Dates
Many KRs and activities include target dates in their text (e.g. "by 5/1/2026", "by 06/30/2026"). Parse these dates and set the `duedate` field on the Jira ticket in `YYYY-MM-DD` format. Add `"duedate": "2026-05-01"` to `additional_fields`. If no date is found in the text, leave duedate unset.

### Dependency Links
Some KRs are tagged with dependency markers like `[DEP/DoorDash/KR1.1]` or `[DEP/Uber]`. When a dependency references another KR (e.g. `[DEP/DoorDash/KR1.1]` references KR1.1):
1. After all tickets are created, resolve the referenced KR to its Jira issue key
2. Use `mcp__atlassian__jira_create_issue_link` to create a "Blocks" link between the dependency and the dependent KR (the referenced KR blocks the current KR)
3. If the dependency is external only (e.g. `[DEP/Uber]` with no KR reference), add a comment on the ticket noting the external dependency instead of creating a link

## Document URL
$ARGUMENTS
