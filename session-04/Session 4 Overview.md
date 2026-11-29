# Session 4 Overview: Bright Futures Reserve Steward

These materials are for the live n8n demo in Session 4 of the GenAI Academy for Nonprofits. The demo follows the pattern of the "AI Builder with n8n" course (Week 1, Day 5, equity portfolio rebalancer) and turns it into a non-profit case. All data is synthetic.

| File | What it is |
|---|---|
| `BF_Reserve_Steward.json` | The n8n workflow: 14 nodes, which are a form, an AI Agent with a model and 8 tools, an If node and 2 Pushover nodes. Import it into n8n. |
| `BF_Reserve_Portfolio_Demo_b2b_20261114/` | Starting data for the demo. `Reserve.csv` has the 22 holdings; `Needs_and_Policy.csv` holds the needs and rules. |
| `Session4_Build_It_At_Home_Reserve_Steward_20261114.pdf` | Guide to building the demo yourself. |
| `GenAI_Bootcamp_Session_04_Agentic_AI_n8n_20261114.pdf` | Session slides. |

## Setup order (about 1 hour the first time)
1. Create the accounts: n8n, OpenRouter, Google (for Sheets and Gmail), Marketstack (free plan) and Pushover.
2. Make a Google Sheet with two tabs, **Reserve** and **Needs_and_Policy**, and import the matching CSV into each tab.
3. Add the formulas to the **Reserve** tab. The agent reads these values to check the plan against the policy rules. The holdings are in rows 2–23.
   - Insert a column **Total Value** between **Price** and **New Quantity After Rebalancing**, so that it becomes column H and New Quantity becomes column I.
   - Add two more column headers: **New Total Value** in J and **New Weight** in K.
   - Fill these formulas down rows 2–23:

     | Column | Row 2 formula |
     |---|---|
     | H: Total Value | `=F2*G2` |
     | J: New Total Value | `=I2*G2` |
     | K: New Weight | `=J2/$J$24` |

   - Add the summary rows below the holdings. Put each label in column A and the formulas in columns H (current) and J (after rebalancing):

     | Row | Label in column A | Column H | Column J |
     |---|---|---|---|
     | 24 | `TOTAL:` | `=SUM(H2:H23)` | `=SUM(J2:J23)` |
     | 25 | `What proportion is Equity?` | `=SUMPRODUCT(H2:H23,D2:D23)/H24` | `=SUMPRODUCT(J2:J23,D2:D23)/J24` |
     | 26 | `What proportion is Fixed Income?` | `=SUMPRODUCT(H2:H23,E2:E23)/H24` | `=SUMPRODUCT(J2:J23,E2:E23)/J24` |
     | 27 | `What proportion is SGOV (cash-like)?` | `=H23/H24` | `=J23/J24` |
     | 28 | `Largest single company stock share?` | `=MAX(H2:H11)/H24` | `=MAX(J2:J11)/J24` |
     | 29 | `Cash released for programs:` | | `=H24-J24` |

   - These formulas assume the row order in `Reserve.csv`: the 10 single-company stocks are in rows 2–11, and SGOV is in row 23. If you add or reorder holdings, adjust the ranges.
   - Keep a clean copy of the finished sheet, so you can reset it after each run.
4. Import the JSON into n8n.
5. Add the credentials.
6. In nodes 4, 5, 7 and 8, choose your sheet.
7. In nodes 11, 13 and 14, paste your Pushover user key.
8. In node 10, set the recipient address.
9. Do one rehearsal run and keep that execution as your fallback.

## The goal
- Release $18,500 for the two board-approved needs, and do not fund the pending Code Club trip.
- Bring the reserve back to 50/50 (±5 points), with SGOV at least 10% and no single company above 5%.
- Email a proposal to the finance committee. The agent never places trades.
