# Session 4 demo materials: Bright Futures Reserve Steward

These materials are for the live n8n demo in Session 4 of the GenAI Academy for Nonprofits. The demo follows the pattern of the "AI Builder with n8n" course (Week 1, Day 5, equity portfolio rebalancer) and turns it into a non-profit case. All data is synthetic.

| File | What it is |
|---|---|
| `BF_Reserve_Steward.json` | The n8n workflow: 14 nodes, which are a form, an AI Agent with a model and 8 tools, an If node and 2 Pushover nodes. Import it into n8n. |
| `BF_Reserve_Portfolio.xlsx` | The Session 4 version of `portfolio.xlsx`. The **Reserve** tab has 22 holdings and summary formulas; the **Needs_and_Policy** tab holds the needs and rules. |
| `Reserve.csv`, `Needs_and_Policy.csv` | The same two tabs as plain CSV files. |
| `agent_prompt.txt` | The prompt for the AI Agent node. |
| `canvas_BF_Reserve_Steward.png` | The workflow canvas, with numbered badges in build order (these match slide 10). |
| `Session_4_Demo_Steps_Reserve_Steward_20261110.docx` / `.pdf` | Step-by-step setup for every node: its settings, tool descriptions, how to run it, the expected result and troubleshooting. |

## Setup order (about 1 hour the first time)
1. Create the accounts: n8n, OpenRouter, Google (for Sheets and Gmail), Marketstack (free plan) and Pushover.
2. Upload the xlsx to Google Drive, then choose **File → Save as Google Sheets**. Keep a clean copy of the sheet.
3. Import the JSON into n8n.
4. Add the credentials.
5. In nodes 4, 5, 7 and 8, choose your sheet.
6. In nodes 11, 13 and 14, paste your Pushover user key.
7. In node 10, set the recipient address.
8. Do one rehearsal run and keep that execution as your fallback.

## The goal
- Release $18,500 for the two board-approved needs, and do not fund the pending Code Club trip.
- Bring the reserve back to 50/50 (±5 points), with SGOV at least 10% and no single company above 5%.
- Email a proposal to the finance committee. The agent never places trades.
