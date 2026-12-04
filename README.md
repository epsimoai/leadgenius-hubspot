# 🚀 LeadGenius to HubSpot High-Speed Synchronization Pipeline

This repository holds the `leadgenius-hubspot` agent skill (in [`skills/leadgenius-hubspot/`](skills/leadgenius-hubspot/SKILL.md)), an add-on to [LeadGenius](https://app.leadgenius.app) that imports LeadGenius leads into HubSpot. It is maintained by Epsimo AI. The skill was formerly published as `hubspot-leadgenius`.

## Install the agent skill

```bash
npx skills add epsimoai/leadgenius-hubspot
```

The `skills` CLI needs Node.js 22.20 or later. The skill's scripts need Python 3 with the `requests` and `python-dotenv` packages:

```bash
pip install requests python-dotenv
```

### Claude Code

Install it as a plugin from the [Epsimo AI marketplace](https://github.com/epsimoai/marketplace). In a Claude Code session:

```
/plugin marketplace add epsimoai/marketplace
/plugin install leadgenius-hubspot@epsimoai
```

From a terminal, the same steps are `claude plugin marketplace add epsimoai/marketplace` and `claude plugin install leadgenius-hubspot@epsimoai`. The plugin's skill runs as `/leadgenius-hubspot:leadgenius-hubspot`.

Or install it as a personal skill in `~/.claude/skills/leadgenius-hubspot/` (drop `-g` for the project folder `.claude/skills/leadgenius-hubspot/`):

```bash
npx skills add epsimoai/leadgenius-hubspot -a claude-code -g
```

### Claude.ai and Claude Desktop

Build a ZIP that contains the skill folder, not loose files:

```bash
git clone https://github.com/epsimoai/leadgenius-hubspot
cd leadgenius-hubspot/skills && zip -r leadgenius-hubspot.zip leadgenius-hubspot
```

In Claude, open Customize > Skills and upload `leadgenius-hubspot.zip`. Skills need "Code execution and file creation" turned on in Settings > Capabilities. For the skill to call the LeadGenius and HubSpot API, also allow network egress (on Team and Enterprise plans, an owner controls the allowed domains).

### Kiro

```bash
npx skills add epsimoai/leadgenius-hubspot -a kiro-cli
```

This installs into `.kiro/skills/leadgenius-hubspot/` (with `-g`, `~/.kiro/skills/leadgenius-hubspot/`). In the Kiro IDE you can instead open the Agent Steering & Skills panel, choose + > Import a skill > Import skill from a repository URL, and paste `https://github.com/epsimoai/leadgenius-hubspot/tree/main/skills/leadgenius-hubspot`.

### Cursor

```bash
npx skills add epsimoai/leadgenius-hubspot -a cursor
```

This installs into `.agents/skills/leadgenius-hubspot/` (with `-g`, `~/.cursor/skills/leadgenius-hubspot/`). Invoke it with `/` in Agent chat.

### OpenAI Codex

```bash
npx skills add epsimoai/leadgenius-hubspot -a codex
```

This installs into `.agents/skills/leadgenius-hubspot/` (with `-g`, `~/.agents/skills/leadgenius-hubspot/`). In Codex you can also ask `$skill-installer` to install `https://github.com/epsimoai/leadgenius-hubspot/tree/main/skills/leadgenius-hubspot`. Invoke it with `$leadgenius-hubspot` or `/skills`.

### Any agent that supports Agent Skills

Run `npx skills add epsimoai/leadgenius-hubspot` and pick your agent, or copy the `skills/leadgenius-hubspot/` folder into the agent's skills folder. See the [skills CLI agent list](https://github.com/vercel-labs/skills/blob/main/docs/agents.md) for supported agents and their paths.

### Credentials

| Variable | Status | Where to get it |
| --- | --- | --- |
| `LGP_API_KEY` | Required | In the [LeadGenius app](https://app.leadgenius.app), open Settings → API, then create or copy your API key |
| `HUBSPOT_ACCESS_TOKEN` | Required | In HubSpot, open **Settings > Integrations > Private Apps**, create a private app with the scopes in the skill's §2, then copy its access token (see [How to obtain your HubSpot Token](#how-to-obtain-your-hubspot-token)) |
| `HUBSPOT_API_KEY` | Required for `lg_full_to_hs.py` and `lg_api_to_hs.py` | The same HubSpot access token; these two scripts read only this name |
| `LGP_CLIENT_ID` | Required for `lg_full_to_hs.py` and `lg_api_to_hs.py` | The LeadGenius client ID the leads belong to; these two scripts exit with an error when it is unset |
| `LGP_ADMIN_KEY` | Optional | LeadGenius administrator credential, for LeadGenius account administrators only (former name `LGP_MASTER_KEY`, still read) |

Create a LeadGenius account at https://app.leadgenius.app. You need a HubSpot account. Keep keys and tokens out of chats, prompts and commits.

### Sample prompt

> Import the leads in `leads.csv` from LeadGenius into HubSpot, then create the companies and set each contact's primary company.

[LeadGenius homepage](https://app.leadgenius.app)

## About the pipeline

A robust, fully-automated Python integration pipeline designed to extract highly enriched leads from the [LeadGenius Automation API](https://app.leadgenius.app) and dynamically inject them into [HubSpot CRM](https://www.hubspot.com/).

This repository serves as a fully functional CLI toolkit for RevOps engineers and SDR Managers looking to replace manual CSV uploads and securely transfer rich, JSON-nested AI data attributes (scores, logic recommendations, complex company overviews, and HTML-formatted outreach emails) directly into custom CRM properties.

---

## ⚡ Core Features

*   **Optional LeadGenius Administrator Credential:** LeadGenius account administrators can set `LGP_ADMIN_KEY`, an optional LeadGenius administrator credential that the full import script sends as the `X-Admin-Key` header. Everyone else uses `LGP_API_KEY` only.
*   **Dynamic CRM Schema Creation:** Intelligently pings the HubSpot `v3/properties` schema endpoints on execution. It dynamically establishes a dedicated "LeadGenius AI Insights" nested property group and creates 40+ custom properties natively under the `lg_` prefix exactly where they do not already exist.
*   **Idempotent Data Upserts:** Completely immune to duplication bugs. The pipeline batches lead profiles into 100-contact arrays and utilizes the HubSpot High-Volume Import API natively leveraging standard `Email` fields as programmatic uniqueness triggers.
*   **Deep JSON Payload Extraction:** Natively unpacks the highly-complex AI strings and `capture_all` arrays. Translates deeply nested `{"subject": "...", "content": "<br>"}` objects into pristine readable HubSpot text areas without HTML artifacts.
*   **Integer Force Formatting:** Automatically intercepts and cleans faulty string arrays (e.g., converting `"72.0"` natively to integer `'72'`) so that HubSpot filtering schemas operate reliably.

---

## 🛠 Prerequisites & Installation

### 1. Environment Setup

Ensure you have Python 3 installed. Navigate to the project root and install the basic required HTTP dependencies:

```bash
pip install requests python-dotenv
```

### 2. Required Authentication Variables (.env)

Create a strict `.env` file at the root of the project structure. Do not commit this file to version control.

```env
# Standard LeadGenius Token
LGP_API_KEY=your_standard_lg_token

# Optional: LeadGenius administrator credential, for account administrators only
LGP_ADMIN_KEY=your_leadgenius_admin_key

# LeadGenius client ID the leads belong to (required by lg_full_to_hs.py and lg_api_to_hs.py)
LGP_CLIENT_ID=your_leadgenius_client_id

# HubSpot Private App Authentication Link
HUBSPOT_API_KEY=your_private_app_bearer_token
```

#### How to obtain your HubSpot Token
1. In HubSpot, navigate to **Settings > Integrations > Private Apps**.
2. Click **Create Private App** and name it `LeadGenius Sync`.
3. Under **Scopes**, absolutely ensure you grant:
   - `crm.objects.contacts.read` & `write`
   - `crm.schemas.contacts.read` & `write`
4. Copy your generated **Access Token**.

---

## 🚀 Usage Guide

### Full Database Synchronization
To completely orchestrate a global synchronization of your entire campaign array straight into your existing CRM layout:

```bash
python3 skills/leadgenius-hubspot/scripts/lg_full_to_hs.py
```

**Step-by-step Execution Flow:**
1. **Schema Check:** Quickly queries your portal schemas, automatically injecting custom properties (`lg_company_description`, `lg_ai_score`, etc.) safely into a dedicated folder without destructive overrides.
2. **Metadata Fetching:** Resolves thousands of Target Entity IDs sequentially.
3. **Payload Download:** Utilizing your `.env` master keys, caches fully-enriched JSON details for every Target Entity securely into local OS memory matrices.
4. **Mass Upload:** Formats arrays and blasts the cleaned, parsed leads directly to the CRM Batch injection endpoints seamlessly!

---

## 👔 Optimizing SDR Workflows inside HubSpot

Due to HubSpot API limitations prohibiting external scripts from rewriting UI View interfaces, SDR Administrators must manually execute the following layout tweaks to extract maximum value from this synchronization:

1. **The SDR View (Table Layout):** Navigate to **Contacts > Add View > Create New View**. Surface target columns: `Mobile Phone`, `LG AI Score`, `LG Recommendation`, `LG LinkedIn URL`. Save this View as a Shared Entity so the entire outbound floor can execute down the pipeline flawlessly.
2. **The Sales Dashboard Sidebar (Record Level):** Click the Settings gear, go to **Objects > Contacts > Record Customization**, and edit the **Left Sidebar**. Create a structural component titled **LeadGenius AI Insights** and pin all `lg_` properties directly to the top so Sales Development Reps don't have to scroll to view AI analytics during live calls.

---

*This project structure integrates universally with modern Anthropic AI Coding standard practices (SKILL.md). Check the bundled [SKILL.md](skills/leadgenius-hubspot/SKILL.md) file for the specialized execution patterns used by internal autonomous IDE agents.*

## License

MIT. See [LICENSE](LICENSE).
