# P2P AI Agent on n8n

A Procure-to-Pay chat agent built in **n8n** with **Google Gemini**. It calls my **Workato API Platform** endpoints as tools, so every action runs through the same governed Workato recipes as the rest of my P2P project.

> Independent portfolio project, built on an n8n cloud trial. The Oracle ERP is a database simulation and the vendor APIs are mocks. No API keys or credentials are stored in this repository.

## What it does

- **search_purchase_orders**: GET /po-search, finds approved POs by department, item or PO number
- **create_purchase_request**: POST /create-prs, creates a request only after the user says yes
- **check_request_status**: GET /search-requests, looks up requests by request ID or email

A created request goes to Slack for manager approval, and the agent can then report it as Approved.

## How it is built

```
User -> Chat Trigger -> AI Agent (system message)
                          |-- Google Gemini (chat model)
                          |-- Simple Memory
                          |-- 3 HTTP Request tools -> Workato API Platform
                                -> P2P082 Search POs    -> Oracle ERP
                                -> P2P083 Create PRs    -> App Requests table -> Slack approval
                                -> P2P084 Request Check -> App Requests table
```

The diagram source is in `diagram/` (open it at app.diagrams.net).

## Problems I hit and how I fixed them

1. **The AI swapped fields.** It sent "Monitors" as the department and "IT" as the item, and once sent the email as the item. Fix: every body field uses a typed `$fromAI(name, hint, type)` expression with a plain-English hint.
2. **The agent picked the wrong tool**, because all three were named "HTTP Request". Fix: clear tool names that describe the action.
3. **The agent said a request was created when Workato had returned 400.** Fix: a system-message rule never to claim success without a request ID, and to show the error instead.
4. **A 404 "not found" crashed the chat.** Fix: the HTTP tools use Never Error, so the agent reads the 404 and asks a better question.
5. **Gemini rejected the conversation** after failed tool calls ("function call turn comes immediately after a user turn"). Fix: reset the chat memory and use a stable model.

## How to import

1. In n8n, open Workflows, then Import from File, and pick the workflow JSON.
2. Add your own Google Gemini credential to the chat model.
3. Create a Header Auth credential named `api-token` with your Workato API key, and select it on the three tools.
4. Change the three tool URLs to your own Workato API endpoints.

## Related

- My Workato P2P project and the Python version of this agent (Gemini + Streamlit) are on my GitHub profile.
