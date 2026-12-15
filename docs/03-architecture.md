# 3. Architecture

## Prototype

A single-file HTML/JavaScript application. All data is synthetic and held in browser memory. Sign-in, matching, categorization, undo and audit are computed client-side.

## Proposed production design

```
 State 834 file
      |
      v
 Extraction (document intelligence)  ->  Azure SQL staging table (stg_834_member)
      |
      v
 Data Quality Gate  ->  Matching engine (Tier 1a / 1b / 2)  ->  Tier 3 LLM matching agent
      |                                                              |
      |                                                  Verification agent (second check)
      v                                                              |
 Review UI (Guided Review) <-----------------------------------------+
      |
      v
 Single MCP server (one governed write path)  ->  Member master system
      |
      v
 Audit log + Governance scorecard
```

| Component | Role |
|-----------|------|
| Staging table | Each record is stored on its own, including `refQ4LinkedId`, before DQ and matching. Matching never reads raw segment text. |
| Matching engine | Deterministic lookups first, then weighted scoring. |
| LLM matching agent | Reasons only over what earlier tiers missed. Its score never creates a member on its own. |
| Verification agent | A second agent checks the first agent's reasoning. |
| Single MCP server | The only path to the member master, which makes extension to other programs a one-time build. |
| Security boundary | PHI stays inside the organization's cloud tenant; agents reach the master only through the MCP server. |

Controls listed above are **proposed** and need validation with security and compliance teams.
