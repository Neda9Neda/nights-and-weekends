# ActionPilot — n8n workflow files

Six importable n8n workflows. These are the real files from the build, with every secret and
instance identifier replaced by a named placeholder, and dead disabled nodes removed.

**They have not been re-tested in a clean n8n instance since sanitising.** Treat them as a
reference implementation you'll need to wire up, not a turnkey import.

| File | Role |
|---|---|
| `WF_GmailIngest.json` | Watches Gmail for the trigger label |
| `WF1_IngestExtract.json` | LLM extraction: email → ActionCard |
| `WF2_ApproveVerify.json` | Validation + decision API (approve / reject / clarify) |
| `WF3_ExecuteState.json` | Execution against the Trello API + state management |
| `WF4_ReviewAPI.json` | Read-only queue and detail API for the dashboard |
| `WF0_TestHarness.json` | Injects simulated email so the pipeline can be tested end to end |

## Placeholders you must replace

Nothing here works until you supply your own values. Every one of these is a placeholder,
not a real credential:

| Placeholder | What it is |
|---|---|
| `YOUR_TRELLO_API_KEY` | Trello API key |
| `YOUR_TRELLO_API_TOKEN` | Trello API token |
| `YOUR_TRELLO_LIST_ID` | The Trello list new cards are created in |
| `YOUR_TRELLO_BOARD_ID` | The Trello board (long form) |
| `YOUR_BOARD_SHORT_ID` | The Trello board (short form, used in URLs) |
| `YOUR_GMAIL_CREDENTIAL_ID` | n8n credential reference for Gmail |
| `YOUR_OPENAI_CREDENTIAL_ID` | n8n credential reference for the LLM |
| `YOUR_CREDENTIAL_ID` | Other n8n credential references |
| `YOUR_GMAIL_LABEL_ID` | The Gmail label id used as the trigger |
| `YOUR_DATA_TABLE_ID` | n8n Data Table holding `action_cards` |
| `YOUR_N8N_INSTANCE_ID` | n8n instance identifier |
| `YOUR_WORKFLOW_ID` | Per-workflow identifier (n8n assigns a new one on import) |
| `YOUR_VERSION_ID` | Workflow version identifier |
| `YOUR_N8N_PROJECT_ID` | n8n project the workflows lived in |
| `YOUR_WEBHOOK_ID` | Webhook path id (n8n assigns a new one on import) |
| `THREAD_ID_PLACEHOLDER` / `MESSAGE_ID_PLACEHOLDER` | Ids in the pinned test fixture in WF1 |
| `your-n8n-instance.example.com` | Your n8n host |

## Import notes

Two things that cost us real time and will cost you the same:

- **Check every node's settings after import.** n8n silently drops query parameters, headers,
  body content and connections on import. The workflow will look right on the canvas and be
  missing half its configuration.
- **Watch for trailing newlines in expressions.** `{{$json.action_card_id}}\n` fails exact-match
  lookups with no error — you simply get zero results and no explanation.

`WF2`, `WF3` and `WF4` must be **active** for the dashboard to work; production webhooks
(`/webhook/...`) only respond when the workflow is active, while test webhooks
(`/webhook-test/...`) only respond while the editor is open.
