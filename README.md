# The Talking Database

**More Clarity at :** https://siddhubn.github.io/Talk-to-DB/

**A voice-enabled relational database assistant | Google Colab + Gemini + ElevenLabs + Neon PostgreSQL**

> [!TIP]
> **Want to try it?** Follow the short [setup guide](SETUP_GUIDE.md) to set it up and run it yourself.

An educational prototype for exploring relational databases, AI-assisted query planning, and voice interfaces. Ask a question in natural language, retrieve real data across related PostgreSQL tables, or propose a database change using your voice. The notebook displays the SQL, results, conversation and approval controls.

**Documentation:** public, account-independent setup guide (December 2026)  
**Notebook:** [The_Talking_Database.ipynb](The_Talking_Database.ipynb)  
**Deployment:** Google Colab, using a standard CPU runtime. No local server, Docker, GPU, public tunnel or separate frontend deployment is required.

> **Start here:** [Automated setup with ChatGPT plugins](#quick-start-automated-setup-with-chatgpt-plugins-recommended) is the recommended route. Connect Neon and ElevenLabs, paste the [one-prompt setup](#quick-start-3--copy-and-paste-provisioning-prompt), then obtain your own credentials and run the notebook. If plugins are unavailable, [manual setup](#11-manual-setup-from-scratch) works without them. Both routes use your own accounts.

## Contents

- [Quick start: automated setup with ChatGPT plugins (recommended)](#quick-start-automated-setup-with-chatgpt-plugins-recommended)

1. [How the application works](#1-how-the-application-works)
2. [Requirements](#2-requirements)
3. [Configure Neon](#3-configure-neon)
4. [Configure ElevenLabs](#4-configure-elevenlabs)
5. [Configure Gemini](#5-configure-gemini)
6. [Set up Google Colab](#6-set-up-google-colab)
7. [Run and test the application](#7-run-and-test-the-application)
8. [Demonstrate reads and writes](#8-demonstrate-reads-and-writes)
9. [Troubleshooting](#9-troubleshooting)
10. [Credit management and safety](#10-credit-management-and-safety)
11. [Manual setup from scratch](#11-manual-setup-from-scratch)
12. [Verification and references](#12-verification-and-references)

### Credential quick reference

After provisioning your own database and agent, collect these five required values before running the notebook. Three are credentials; the model ID and agent ID are configuration identifiers, not API keys.

| Colab secret name | Where to obtain it | Required? |
|---|---|---|
| `DATABASE_URL` | Neon Console → your demo project → **Connect** → full PostgreSQL connection string | Yes |
| `GEMINI_API_KEY` | Google AI Studio → **API Keys** → create or copy an **Auth key** in an eligible free-tier project | Yes |
| `ELEVENLABS_API_KEY` | ElevenLabs → **Developers / API Keys** (or direct settings link) → restricted user API key | Yes |
| `GEMINI_MODEL` | Gemini model ID supported by your API project; start with `gemini-3.5-flash-lite` if available | Yes |
| `ELEVENLABS_AGENT_ID` | ElevenAgents → open Talking Database Demo → copy Agent ID | Yes |

Direct links: [Neon Console](https://console.neon.tech/), [Google AI Studio API Keys](https://aistudio.google.com/apikey), [ElevenLabs API Keys](https://elevenlabs.io/app/settings/api-keys), [ElevenAgents](https://elevenlabs.io/app/agents).

Use the quick start below to provision resources, then follow its credential steps or the detailed instructions in Sections 3–6. Do not paste real credentials into this README or the notebook source.

## Quick start: automated setup with ChatGPT plugins (recommended)

**This is the simplest setup route if both official plugins are available with write access.** Use one prompt to provision the database and voice agent in your own accounts; then enter your own credentials in Colab. For setup without ChatGPT plugins, use Section 11.

The Neon and ElevenLabs integrations support resource provisioning where the required tools and write permissions are available. ChatGPT can perform the supported cloud setup directly; you still need to authorize the connections, obtain the runtime credentials, configure Google Colab, and test the application yourself. Do not assume that connecting a plugin automatically signs the notebook into that service.

> If you already have a compatible demo database and agent in your own accounts, skip provisioning and continue with Sections 3–7. Never reuse resources or credentials from someone else.

### Quick start 1 — What can be automated, and what remains manual?

| Task | Plugin-assisted setup | Your responsibility |
|---|---|---|
| Connect Neon and ElevenLabs accounts | ChatGPT can guide you to the plugins | Install, sign in, authorize and approve as needed |
| Create dedicated Neon project/database | Yes, if creation access is granted | Confirm the correct Free organization and approve creation |
| Create seven tables, constraints and relationships | Yes, through SQL tools | Review the target before authorizing changes |
| Seed 201 synthetic records and check joins | Yes | Review the verification report |
| Create and configure ElevenLabs agent | Yes, where agent write actions are exposed | Confirm the correct workspace and available Free allowance |
| Create and attach `talkingdb_query` client tool | Yes | Review the attached tool and saved configuration |
| Apply agent authentication and credit safeguards | Yes, where supported | Check any setting that the plugin cannot apply |
| Copy the PostgreSQL connection string | Obtain from Neon Console manually | Store directly in Colab Secrets |
| Create a restricted ElevenLabs runtime API key | Manual in this workflow | Store directly in Colab Secrets |
| Create a Gemini Developer API key | Manual in Google AI Studio | Check free-tier eligibility and store in Colab Secrets |
| Obtain new agent ID and model identifier | Agent ID can be reported; model access depends on your Google project | Copy the actual IDs into the appropriate Colab secrets |
| Configure, run and test Colab | ChatGPT can supply the notebook and instructions | Upload, grant notebook access, run cells, allow microphone and test |

The ChatGPT plugin authorization is for resource management. The notebook uses separate PostgreSQL and HTTP API credentials when it runs. A Neon management API key, an ElevenLabs plugin authorization, or a ChatGPT login is not a replacement for those runtime credentials. Gemini is not required for the plugin provisioning phase, but is required for natural-language queries in Colab.

### Quick start 2 — Install and connect the two plugins

1. Sign in to [ChatGPT](https://chatgpt.com/) in the account/workspace where you intend to perform the setup. Open **Plugins** from the sidebar, or visit the [Plugin Directory](https://chatgpt.com/plugins).
2. Search for **Neon**. Check the provider and capabilities on the official [Neon plugin listing](https://openai.com/business/plugins/neon/). Open the listing, select **Install plugin** or **Connect** as offered, and complete the provider sign-in and authorization steps. Select the Neon organization you own or are authorized to use. For a fresh demo, use a Free organization with room for another project.
3. Return to the directory and search for **ElevenLabs**. The provider's [MCP integration page](https://elevenlabs.io/mcp) also provides a route to its ChatGPT integration. Install/connect the official plugin, sign in to ElevenLabs, and select the intended workspace. Ensure it has agent management access, not merely voice playback access.
4. Open your profile menu → **Settings → Plugins** (or **Apps** if shown by your interface). Select each plugin/connected app and verify its provider account and connection status. Check that the target resources are in the intended account before permitting any write action. The Neon login email may not be exposed by its tools; verify the organization and console separately if necessary.
5. Review action permissions. A setting that asks before writes, such as **Any changes**, is suitable for a first-time setup. Do not enable unrestricted access solely to avoid confirmation prompts. Provider permissions and workspace restrictions still apply.
6. Start a new chat in a mode that supports both plugins (for example, ChatGPT Work if available to you). Select Neon and ElevenLabs through the tools menu or `@` mentions if your interface supports them. Attach this `README.md` and the supplied `The_Talking_Database.ipynb` to that chat before pasting the prompt below.

Plugin availability and write support depend on the ChatGPT plan, workspace, role, region and supported chat surface. A visible directory listing does not guarantee that you can install or invoke the required actions on your account. The free-tier goal applies to the application services; ChatGPT plugin access itself may require an eligible plan. If a plugin is disabled, read-only, unavailable or requires an administrator, use the manual route in Section 11 for that service rather than trying to bypass its controls. No local MCP server or developer-mode custom connector is required for the official-plugin route.

### Quick start 3 — Copy-and-paste provisioning prompt

**Before using this prompt:** attach both this README and the public notebook. This ensures ChatGPT can use the exact schema and seed SQL from Section 11.1, rather than inventing a different database that the notebook cannot query. Select both connected plugins in the chat if necessary.

The prompt authorizes creation of a dedicated demo only, subject to the app's normal approval requests. It does not authorize changing unrelated resources or starting paid services.

#### Simple one-prompt setup

For most users, attach both repository files to ChatGPT, select the two connected plugins, and paste this prompt:

```text
Set up The Talking Database in my own connected Neon and ElevenLabs accounts.
Read the attached README.md and The_Talking_Database.ipynb first. Use the
connected plugins to execute the setup, following the exact schema, seed SQL,
agent prompt, client tool and credit safeguards in this README (Section 11).
Create only a dedicated demo on existing free allowances: seven related
PostgreSQL tables, 201 fictional records, and a private ElevenLabs agent with
the talkingdb_query client tool. Verify the database counts and five-table
JOIN, and read back the saved agent settings. Do not modify unrelated resources,
create duplicates, enable billing, or start a voice call. Respect any required
approval and ask if the target account or free allowance is ambiguous.
Report the actual resource IDs, verified results and any blockers. Guide me
to obtain my Neon connection string, Gemini API key, ElevenLabs API key,
agent ID and supported Gemini model ID, then configure all five Colab Secrets
and run the notebook. Never request or expose raw credentials in chat.
```

If the assistant needs more explicit provisioning requirements, use the detailed prompt below instead. You do not need to submit both prompts or provision the resources twice.

#### Detailed provisioning prompt

```text
Set up The Talking Database educational prototype in my own accounts using
my connected official Neon and ElevenLabs ChatGPT plugins. I have attached
README.md and The_Talking_Database.ipynb as the implementation source
of truth. Read both before making changes. Perform the supported setup
through the connected tools, not just by giving me SQL or a tutorial.

GOAL AND BOUNDARIES
- Provision a real, isolated PostgreSQL relational database and a private
  ElevenLabs voice agent compatible with the supplied Google Colab notebook.
- Target only existing free allowances: no subscription upgrades, paid
  overages, purchased credits, payment methods, paid add-ons, public tunnels,
  or live voice/simulation tests that consume credits during provisioning.
- List the connected Neon organizations and identify the ElevenLabs workspace
  if the tools expose it. Use my intended Free organization/workspace. If the
  target is ambiguous or a free allowance cannot be established, report the
  uncertainty and ask me before making that change.
- Inspect for an existing compatible demo first. Reuse it only when verified
  and authorized; do not overwrite or reseed existing data. If it is missing,
  create a new isolated demo. Do not touch unrelated databases, projects,
  branches, agents, tools, or account-wide settings. Do not drop or truncate
  anything. Respect every required action confirmation.

A. NEON POSTGRESQL
1. Create a dedicated project named Talking Database Demo (or report the
   verified existing one). Prefer Singapore / aws-ap-southeast-1 if
   supported, otherwise use a supported free region and report the choice.
2. Use the default branch main, database talkingdb, schema demo and a demo
   database role, preferably talkingdb_owner. Use supported Free-plan
   compute defaults; do not override settings the plan does not permit.
3. In the fresh empty talkingdb database, execute the exact schema and seed
   SQL in README Section 11.1 once, in a transaction if supported. Do not
   substitute different column names, types, IDs, or relationships.
   Required tables and initial row counts:
   departments 4, faculty 8, students 32, courses 8, enrollments 64,
   companies 5, applications 80 (201 rows in total).
   Relationships: departments -> students/faculty/courses;
   faculty -> courses; students + courses -> enrollments;
   students + companies -> applications.
   Preserve primary keys, foreign keys, unique and NOT NULL constraints,
   student USNs as text with leading zeroes, semester range 1-8,
   marks range 0-100, and allowed application statuses.
4. Verify table names, columns, foreign keys and row counts using read-only
   SQL. Run a five-table JOIN over students, departments, enrollments,
   courses and faculty for student 001 (Rahul). For an unmodified
   seed the two results are Databases / Anita Rao / 70 and Algorithms /
   Vikram Shah / 77, both in Computer Science. Verify company offers with
   an aggregate JOIN as well. Report actual query results, not assumed ones.
   If reusing a modified demo, report its actual counts without resetting it.
5. Report the actual organization, project name/ID, project console link,
   branch, database and role. Do not retrieve or display database passwords,
   connection strings containing passwords or other secret material in chat.

B. ELEVENLABS
1. Create a new English voice agent named Talking Database Demo if no
   compatible, authorized demo already exists. Use a standard available
   voice and greeting: Ready. Ask me about the database.
2. Apply the exact system prompt from README Section 11.2. The agent must
   invoke talkingdb_query for live database requests, never invent results,
   keep answers to two short sentences, preserve USNs and require visible
   notebook approval for every write. Notebook approval result messages
   should be summarized without calling the tool again.
3. Create and attach a CLIENT tool, not a webhook or server tool, with:
   name: talkingdb_query
   description: Execute a database question or student CRUD request in Colab
                and return actual results.
   input: object with required string property question, containing the
          complete request and relevant conversation context.
   expects_response / wait for response: true
   response timeout: 30 seconds
   Use the provider's supported client tool schema. Verify the tool is
   attached to this agent, not only present in the workspace tool list.
4. Select an available economical managed internal LLM (Flash-Lite class
   if supported), temperature 0, maximum output 180 tokens. Disable backup
   LLM, parallel tool calls, RAG, file uploads and speculative generation
   where supported. The notebook separately uses my Gemini Developer API
   key for SQL reasoning. Do not configure a custom LLM endpoint or request
   my Gemini API key inside the conversation.
5. Enable private agent authentication / signed URL requirement.
   Set maximum conversation duration to 180 seconds, silence disconnect
   to 30 seconds, daily call limit to 2 and agent concurrency to 1.
   Disable bursting, queueing, and voice recording where supported.
   Enable client events: audio, interruption, agent_response,
   user_transcript, agent_response_correction, client_tool_call, ping,
   conversation_initiation_metadata, as supported by the current API.
6. Save/publish the agent settings and read them back to verify the actual
   values, particularly authentication, duration cap and client tool.
   If a setting is not supported, state the exact manual change needed.
   Do not start a voice call or run a potentially billable simulation.
7. Report the actual agent name, agent ID and attached tool ID. Never
   return an API key or signed session URL in chat.

C. COLAB AND CREDENTIAL HANDOFF
1. Reuse the attached The_Talking_Database.ipynb; keep its SQL
   validation, read-only queries, student-only parameterized writes,
   approval controls and usage caps. Do not modify existing cloud data to
   test a write. The notebook is not to be connected to production data.
2. Give me the exact console navigation to obtain DATABASE_URL from the
   newly verified Neon project, a restricted ELEVENLABS_API_KEY in the
   correct workspace (ElevenAgents Write and User Access), and a free-tier
   GEMINI_API_KEY from Google AI Studio. Never ask me to paste the secret
   values in chat or hard-code them in a notebook.
3. Report the actual ELEVENLABS_AGENT_ID and guide me to add it as a Colab
   secret. The notebook requires this secret and has no
   hard-coded agent ID.
4. Guide me to choose GEMINI_MODEL from my project's supported free-tier
   generateContent models. Start with the README recommendation only if
   still available. The model name is not an API key. Explain how to verify
   available models and test one without using ElevenLabs credits.
5. Explain how to upload the notebook, set all five Colab secrets and grant
   Notebook access, run the cells, test typed mode, and finally start and
   stop a short voice session. Do not claim that Colab or microphone access
   was tested unless actually executed in that environment.

D. COMPLETION REPORT
Return a table showing what was actually created, reused, configured,
verified, skipped, blocked, or still needs manual work. Include the actual
non-secret resource IDs, seed counts and JOIN result, agent limits, and
next steps. Do not claim completion for an action that was not performed.
If any connector cannot write or a provider restriction prevents a step,
complete the safe supported steps and provide precise manual instructions
for the remaining work. Keep everything on free allowances; no paid fallback.
```

When ChatGPT presents a confirmation, check the organization/workspace, resource name, and intended write action before approving. A correct provisioning response includes verified resources and actual query output, not simply a proposed architecture. If a creation attempt partially succeeds, continue with the reported resource IDs; do not blindly resend the prompt and create duplicates.

### Quick start 4 — Obtain the credentials after plugin provisioning

Use the actual resource identifiers from your own provisioning report. The following steps remain manual even when both cloud platforms were successfully provisioned through ChatGPT.

#### A. Neon: `DATABASE_URL`

1. Open [Neon Console](https://console.neon.tech/) and select the organization and project named in the provisioning report.
2. Click **Connect** (the **Connect to your branch** dialog). Choose `main`, the primary/read-write compute if shown, database `talkingdb`, and the demo role reported by ChatGPT (preferably `talkingdb_owner`).
3. Turn connection pooling off for a direct connection for this small demo, or keep it on if preferred. Choose the plain connection string format and copy the full PostgreSQL URI. Keep all SSL parameters intact.
4. Save it directly as the Colab secret `DATABASE_URL`. Do not paste it into the ChatGPT provisioning conversation. The notebook expects a `.neon.tech` host and the `/talkingdb` database path.
5. See Section 3.2 for the complete example format, connection verification, and password troubleshooting. No Neon management API key is needed for the notebook.

#### B. Google Gemini: `GEMINI_API_KEY` and `GEMINI_MODEL`

1. Sign in to [Google AI Studio](https://aistudio.google.com/) with your own Google account. Open [API Keys](https://aistudio.google.com/apikey).
2. Create or select an eligible Gemini API project. Check that the project uses free-tier quota and do not enable paid billing. Choose **Create API key** and the supported **Auth key** option where offered. See Section 5.1 for key-type and legacy-key guidance.
3. Copy the key privately into `GEMINI_API_KEY` in Colab. The Gemini API key does not need to be sent to ElevenLabs or ChatGPT.
4. Check [model pricing](https://ai.google.dev/gemini-api/docs/pricing) and [rate limits](https://aistudio.google.com/rate-limit), then use the model listing diagnostic in Section 5.3 with your own key. Choose an available text-generation model with free quota that supports the notebook's JSON query planning. `gemini-3.5-flash-lite` is the guide's recommended starting candidate; use a verified alternative if it is unavailable.
5. Set `GEMINI_MODEL` to the exact tested model ID without a `models/` prefix. The public notebook requires this model ID explicitly. A model listed by the API is not proof that it has free quota; verify both quota and a small test generation.

#### C. ElevenLabs: `ELEVENLABS_API_KEY` and `ELEVENLABS_AGENT_ID`

1. Sign in to [ElevenAgents](https://elevenlabs.io/app/agents) in the workspace used for provisioning. Open your newly created or verified demo agent.
2. Copy its actual Agent ID (an `agent_...` identifier) from the agent's details or dashboard copy control. Compare it with the provisioning report. Confirm that the agent is private/authenticated, has a 180-second maximum duration, and the `talkingdb_query` client tool is attached.
3. Open [API Keys](https://elevenlabs.io/app/settings/api-keys), or **Developers → API Keys** if offered in your dashboard. Create a dedicated restricted user API key named `Talking Database Colab`.
4. Apply these restrictions:

   | Setting | Select |
   |---|---|
   | Restrict Key | On, where shown |
   | ElevenAgents (formerly Conversational AI) | Write (includes the required agent access in the intended configuration) |
   | User | Access |
   | All other endpoints and administrative permissions | No Access |
   | Per credit refresh period | Custom cap of 5,000 credits if available and suitable for your remaining allowance |
   | Restrict by IP address | Off (Colab egress IP can change) |
   | Auto-disable if leaked | On |

   Separate Text to Speech, Speech to Text, and voice creation permissions are unnecessary for this notebook. Section 4.2 contains the full permission matrix and diagnostic calls. The notebook additionally requires the ElevenLabs account tier to be `free`, with at least 2,000 remaining credits before starting voice. Do not bypass those checks or enable paid usage to get past them.
5. Save the key, copy the secret value into `ELEVENLABS_API_KEY`, and set `ELEVENLABS_AGENT_ID` to your new agent ID. The Agent ID is not itself a secret credential, but must identify your own agent.
6. Follow Section 4.2 Step E to verify subscription access, agent configuration and signed-URL authorization without beginning a voice call. Never publish the signed URL or API key.

### Quick start 5 — Add the five values to Google Colab

1. Visit [Google Colab](https://colab.research.google.com/), choose **File → Upload notebook** (or the **Upload** tab of the open-notebook dialog), and select `The_Talking_Database.ipynb` supplied with this README. Use a standard CPU runtime.
2. Open **Secrets** via the key icon on the left sidebar. Select **Add new secret** or its equivalent. Create each entry with its exact case-sensitive name; paste the value without surrounding quotation marks.

   | Secret name | Value for an independently provisioned demo |
   |---|---|
   | `DATABASE_URL` | Your actual Neon connection URI from Step A |
   | `ELEVENLABS_API_KEY` | Your restricted ElevenLabs user API key from Step C |
   | `GEMINI_API_KEY` | Your Google AI Studio API key from Step B |
   | `ELEVENLABS_AGENT_ID` | The actual `agent_...` ID from your own provisioning report |
   | `GEMINI_MODEL` | The tested free-tier Gemini model ID from Step B |

3. Enable **Notebook access** for each entry. All five entries are required in the public notebook. The first three are sensitive credentials; the last two are configuration identifiers.
4. Connect the runtime and use **Runtime → Run all**. If you changed a secret after running a cell, rerun the initialization cells or restart the session and run all cells again. Confirm the database smoke tests and `Callbacks ready. Run dashboard cell next.` output appear. The setup must not start voice automatically.
5. In the dashboard's typed mode, ask `How many students are in the database?` Expect 32 for a fresh seed. Then ask `Who teaches Rahul's courses and what marks did he get?` Expect the two verified rows from the provisioning prompt. This tests Gemini and Neon without ElevenLabs voice credits.
6. Only after typed mode works, click **Start voice**, permit the browser microphone, and ask one short question. Click **Stop voice** when finished. An approval button must appear for a proposed student write; do not approve anything unexpected.
7. Use Section 8 for the actual CRUD demonstration and Section 9 for microphone, callback, key permission or Gemini model errors. If only one plugin is available, provision that service using the prompt and complete the other service manually from Section 11. Do not recreate working resources to fix runtime errors.

### Quick start 6 — Completion checklist

- [ ] Both intended provider accounts were connected and authorized, or the missing service was set up manually.
- [ ] A dedicated `talkingdb` database exists with seven compatible tables and verified relationships; fresh seed counts total 201.
- [ ] Actual SQL JOIN results were checked, not merely generated as text.
- [ ] The private ElevenLabs agent has the `talkingdb_query` client tool attached and its cost safeguards verified.
- [ ] The five Colab secret/configuration values belong to this installation, and no raw credential was shared in chat or source code.
- [ ] Database smoke tests and typed Gemini queries succeed.
- [ ] A short authenticated voice session works in the user's browser and is stopped after testing.
- [ ] Write operations are limited to the supported student actions and require visible approval.

**Important:** The provisioning procedure does not guarantee free quotas, plugin write availability, or a successful browser microphone session. The reusable prompt has not been independently tested against every account or plugin configuration. Read the completion report for real outcomes and complete the runtime tests yourself.

References for plugin setup (checked 12 December 2026): [Plugins in ChatGPT](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt), [connecting and managing app accounts](https://help.openai.com/en/articles/20001494-connecting-and-managing-app-accounts-in-chatgpt), [app permissions](https://help.openai.com/en/articles/20001495-managing-app-permissions-in-chatgpt), [Neon plugin](https://openai.com/business/plugins/neon/), and [ElevenLabs MCP integration](https://elevenlabs.io/mcp).

---

## 1. How the application works

```mermaid
flowchart TD
    U[User: voice] --> E[ElevenLabs voice agent]
    E --> T[Client tool: talkingdb_query]
    T --> C[Colab Python callback]
    Q[User: typed question] --> C
    C --> G[Gemini API: query planning]
    G --> V[SQL validation or fixed mutation plan]
    V -->|SELECT| R[Read-only transaction]
    V -->|INSERT / UPDATE / DELETE| A[Review and approve in notebook]
    A -->|Approve| W[Parameterized write transaction]
    A -->|Cancel| X[No database change]
    R --> D[(Neon PostgreSQL)]
    W --> D
    D --> O[SQL and result dashboard]
    O --> E
    E --> S[Short spoken response]
```

| Component | Responsibility |
|---|---|
| Google Colab | Python runtime, browser dashboard, secrets and callbacks |
| ElevenLabs Agents | Speech recognition, conversational interaction, spoken responses |
| Gemini Developer API | Converts a natural-language request into a structured query plan |
| Psycopg | Connects Python to PostgreSQL and executes transactions |
| SQLGlot | Parses and validates generated read queries |
| Neon | Stores persistent relational data and enforces database constraints |

The voice agent uses a client tool named `talkingdb_query`. Browser JavaScript forwards the request to Python through a Colab callback. Gemini plans the query; Python validates it and executes it against the demo database. Results are displayed in the notebook and a compact subset is returned to the agent.

The external Gemini API and the ElevenLabs agent's own language model are separate. Configuring a free Gemini key does not replace ElevenLabs' internal LLM usage or voice charges.

## 2. Requirements

- A normal Google account with access to [Google Colab](https://colab.research.google.com/) and [Google AI Studio](https://aistudio.google.com/).
- The public [The_Talking_Database.ipynb](The_Talking_Database.ipynb) file in this repository.
- Your own Neon account, a dedicated demo project, a PostgreSQL connection string and an eligible free-tier Gemini API key.
- An ElevenLabs account with free credits and an API key permitted to read subscription information and access the existing agent.
- A stable internet connection, a microphone and speakers or headphones. Chrome is recommended for the browser-based voice demo.

The notebook installs its Python dependencies automatically (`psycopg[binary]`, `sqlglot`, and `requests`). A standard CPU runtime is sufficient. No Google AI Pro subscription is required if the Gemini API project is eligible for free usage. Free quotas and access are provider- and project-dependent; do not enable paid billing or overages to resolve a quota error.

## 3. Configure Neon

### 3.1 Open your own demo project

Open [Neon Console](https://console.neon.tech/) and sign in with your own account. Choose the organization and project provisioned through the quick start or Section 11. If neither has been completed, provision the resources first.

| Field | Expected configuration |
|---|---|
| Organization | Your own authorized Free organization |
| Project | `Talking Database Demo` (or your own dedicated project name) |
| Project ID | Generated by Neon; use the ID from your own console |
| Region | Any supported region (Singapore is a suggested option) |
| PostgreSQL | Supported version, using Free-plan defaults |
| Branch | `main` |
| Database | `talkingdb` |
| Schema | `demo` |
| Role | `talkingdb_owner` if available, or the demo role you created |

If the project is not visible, verify your selected account and organization. Do not connect to anyone else's project or to production data.

### 3.2 Obtain the Neon PostgreSQL connection string (`DATABASE_URL`)

**What you need:** a PostgreSQL URI containing the database role, password, compute hostname, database name and connection options. This is not a Neon management API key, project ID, or dashboard URL.

#### Step A — Sign in and choose the project

1. Visit [Neon Console](https://console.neon.tech/) and sign in using the same identity provider/account used when the project was created.
2. If several organizations are visible, switch to your authorized demo organization, matching the provisioning report if you used the plugin route.
3. Open your **Talking Database Demo** project from the projects list. Use your own project link from the provisioning report if available.
4. If the project is missing, verify the selected account and organization. Do not create a duplicate merely to resolve an account mismatch. If the demo has not been created, use the quick start or Section 11 before continuing.

#### Step B — Open the connection dialog

1. Select **Connect** in the Neon Console navigation or project dashboard. The current documentation calls the dialog **Connect to your branch**; some interface versions use a similar connection title.
2. Choose the following connection settings:

   | Dialog field | Select for your demo |
   |---|---|
   | Branch | `main` |
   | Compute | Primary / read-write compute, if a compute selector is displayed |
   | Database | `talkingdb` |
   | Role | `talkingdb_owner` |
   | Connection pooling | Off for a direct URI (recommended for this small demo) |
   | Connection example / format | Plain PostgreSQL connection string, rather than a framework-specific snippet |

3. Copy the full connection string using the copy control. If the password is visually hidden, use the supplied copy/reveal control. Do not copy a masked placeholder.
4. A pooled connection uses a hostname containing `-pooler`; a direct connection does not. The notebook connects only when needed, so a direct connection is adequate. A pooled URI is also an option if needed. Do not manually edit the hostname to change modes; use the dialog toggle.

#### Step C — Recognize and store the correct URI

Example format only (fictional placeholders, not usable credentials):

```text
postgresql://talkingdb_owner:<PASSWORD>@<NEON-HOST>.neon.tech/talkingdb?sslmode=require&channel_binding=require
```

- `talkingdb_owner` is the PostgreSQL role, not your Gmail login.
- The password is the database role password, not your Neon account password.
- The host is a Neon compute endpoint, not `console.neon.tech`.
- `/talkingdb` is the database name; `demo` is a schema within it, not the database name.
- Preserve the actual URI's password encoding and all SSL/channel-binding query parameters. The options shown above are illustrative; use exactly what the console generates.
- If the console supplies a `psql 'postgresql://...'` command or `DATABASE_URL="postgresql://..."` example, copy only the URI itself, without the shell command, variable name or surrounding quotes.

In Colab, add a secret named `DATABASE_URL` and paste the URI as the value. Enable **Notebook access**. See Section 6 for detailed instructions.

The existing notebook rejects database names other than `talkingdb` and hosts not ending in `.neon.tech`. These checks are not a complete project-identity check: personally verify that the URI belongs to your dedicated demo project, not a production project. The current demo uses the owner role and application-level write safeguards; it is not a least-privilege production database deployment.

#### Step D — Verify without making any database changes

After running the dependencies and configuration cells, run this optional diagnostic cell. It does not print your connection string or password.

```python
from psycopg import connect

try:
    with connect(DATABASE_URL, connect_timeout=10) as conn:
        with conn.cursor() as cur:
            cur.execute("SELECT current_database(), current_user")
            print("Database and role:", cur.fetchone())
            cur.execute("SELECT count(*) FROM demo.students")
            print("Students:", cur.fetchone()[0])
except Exception as exc:
    print("Connection failed:", type(exc).__name__,
          "SQLSTATE:", getattr(exc, "sqlstate", None))
    print("Check the project, branch, role, password and network.")
```

Expected on the initial seed: database `talkingdb`, role `talkingdb_owner`, and 32 students. If you have changed the data, the count may differ. This test uses no Gemini generation or ElevenLabs voice credits, but does wake the Neon compute.

If the password was lost or leaked, use Neon’s role password reset workflow and copy a fresh URI. Rotating a role password affects other clients using that role, so do not reset it unnecessarily. Check the organization's current plan and usage limits before the demo.

Reference: [Neon connection documentation (official source)](https://github.com/neondatabase/website/blob/main/content/docs/connect/connect-from-any-app.md), [connection pooling](https://github.com/neondatabase/website/blob/main/content/docs/connect/connection-pooling.md).

### 3.3 Understand the dataset

The database was initially populated with **201 synthetic rows across 7 tables**. Counts can change after approved writes.

| Table | Initial rows | Primary key | Related tables |
|---|---:|---|---|
| `demo.departments` | 4 | `id` | — |
| `demo.faculty` | 8 | `id` | departments |
| `demo.students` | 32 | `usn` | departments |
| `demo.courses` | 8 | `id` | departments, faculty |
| `demo.enrollments` | 64 | `usn, course_id` | students, courses |
| `demo.companies` | 5 | `id` | — |
| `demo.applications` | 80 | `usn, company_id` | students, companies |
| **Total** | **201** | | |

```mermaid
erDiagram
    DEPARTMENTS ||--o{ STUDENTS : includes
    DEPARTMENTS ||--o{ FACULTY : employs
    DEPARTMENTS ||--o{ COURSES : offers
    FACULTY ||--o{ COURSES : teaches
    STUDENTS ||--o{ ENROLLMENTS : has
    COURSES ||--o{ ENROLLMENTS : contains
    STUDENTS ||--o{ APPLICATIONS : submits
    COMPANIES ||--o{ APPLICATIONS : receives
```

Departments: `CSE` (Computer Science), `DS` (Data Science), `ECE` (Electronics), `ME` (Mechanical). Student USNs are text values, for example `001`, not integers. Semesters must be 1–8; marks must be 0–100. Placement statuses are `applied`, `shortlisted`, `offered`, and `rejected` (not all allowed statuses necessarily occur in the seed).

To inspect the data independently, use Neon **SQL Editor**, select `talkingdb` on `main`, and run a read-only query:

```sql
SELECT * FROM demo.students ORDER BY usn;
```

## 4. Configure ElevenLabs

### 4.1 Verify your own agent

Sign in to [ElevenLabs Agents](https://elevenlabs.io/app/agents) in your own workspace and locate the **Talking Database Demo** agent provisioned using the quick start or Section 11. If it does not exist, create it before continuing.

| Field | Value |
|---|---|
| Agent ID | Your own agent ID (copy from ElevenAgents) |
| Client tool name | `talkingdb_query` |
| Tool ID | Generated for your own attached client tool |
| Agent's internal LLM | Available economical managed model (Flash-Lite class if supported) |
| Output token cap | 180 |
| Maximum call duration | 180 seconds |
| Silence timeout | 30 seconds |
| Daily call limit | 2 |
| Concurrent calls | 1 |
| Bursting / speculative generation | Disabled |
| Agent authentication | Enabled |
| Audio recording | Disabled |

These are the intended settings. Verify that they were applied to your own agent. Keep authentication enabled so that the agent requires a signed session URL. The notebook's model selection in Section 5 is for a separate Google API and does not change the ElevenLabs internal model. If ElevenLabs retires its configured LLM, choose an available economical model in the agent settings and publish the change.

### 4.2 Obtain the ElevenLabs API key (`ELEVENLABS_API_KEY`)

The service is branded **ElevenAgents** (previously Conversational AI). The REST paths still use `/v1/convai/`. For this application, you need a user API key authorized for the workspace containing the existing agent, not a voice ID, share link, signed URL or workspace ID.

#### Step A — Sign in and open API Keys

1. Visit [ElevenLabs](https://elevenlabs.io/) and sign in to the account that owns **Talking Database Demo** (see Section 4.1). If multiple workspaces are available, choose the workspace that contains that agent.
2. Open [API Keys](https://elevenlabs.io/app/settings/api-keys) directly. Depending on the dashboard version, it may also be available via **Developers → API Keys**, profile/settings, or workspace administration.
3. Choose **Create API Key**. Use a dedicated user key for the demo, rather than a broad workspace/service-account key. If an existing key already works, you may reuse it without creating another.
4. Set the name to `Talking Database Colab` and enable **Restrict Key** (if the toggle is offered).

#### Step B — Choose the exact API key restrictions

The following labels match the permission choices reported in the current API key form. Select the **Write** and **Access** values below, leaving everything else disabled. Write is the conservative configuration known for this demo; if **Read** alone passes all three checks in Step E, it is preferable for least privilege. The application does not create or edit the ElevenLabs agent at runtime.

| Setting | Recommended selection |
|---|---|
| Per credit refresh period | Set a custom cap of 5,000 credits if available and sufficient (not Unlimited for this demo) |
| Restrict by IP address | Off; Colab runtime egress IPs can change |
| Auto-disable if leaked | On |

**Endpoints**

| Permission | Select |
|---|---|
| Text to Speech | No Access |
| Speech to Speech | No Access |
| Speech to Text | No Access |
| Sound Effects | No Access |
| Audio Isolation | No Access |
| Music Generation | No Access |
| Image & Video Generation | No Access |
| Dubbing | No Access |
| **ElevenAgents** | **Write** |
| Architect | No Access |
| Agents environment variables | No Access |
| Projects | No Access |
| Audio Native | No Access |
| Voices | No Access |
| Voice collections | No Access |
| Voice Generation | No Access |
| Forced Alignment | No Access |
| Ads Engine | No Access |
| Watermark (Beta), under Provenance | No Access |

**Administration**

| Permission | Select |
|---|---|
| History | No Access |
| Models | No Access |
| Pronunciation Dictionaries | No Access |
| **User** | **Access** |
| Workspace | No Access |
| Workspace Analytics | No Access |
| Webhooks | No Access |
| Service Accounts | No Access |
| Group Members | No Access |
| Workspace Members Read | No Access |
| Workspace Members Invite | No Access |
| Workspace Members Remove | No Access |
| Terms of Service Accept | No Access |

For the current form, **User → Access**, not “Read”, is the correct label. The notebook's error text uses the older wording “User read permission”. The agent handles speech internally, so separate standalone speech endpoint permissions are unnecessary. If other endpoint labels appear, leave them disabled unless a documented need arises.

#### Step C — Save the key

1. Create/save the key and copy the complete value when it is displayed. The full value may be shown only at creation; do not rely on being able to retrieve it later.
2. Add `ELEVENLABS_API_KEY` in Colab Secrets, paste the key without quotes, and grant Notebook access.
3. If you rotated the key, replace the old secret and rerun the configuration cell. Revoke a superseded or exposed key when no other application needs it.

Do not use a key-specific credit cap as proof that the entire voice session is free. The provider's plan allowance, internal LLM charges, and usage rules still apply. The notebook specifically requires the account subscription tier to be `free`, at least 2,000 remaining subscription credits, and acceptable billing settings. It does not calculate the remaining key-specific quota.

#### Step D — Obtain the agent ID (`ELEVENLABS_AGENT_ID`)

1. Open [ElevenAgents](https://elevenlabs.io/app/agents) in the same workspace.
2. Select **Talking Database Demo**. Confirm the agent name and attached `talkingdb_query` client tool.
3. Copy its **Agent ID** from the agent identifier/copy control or the detail URL (if the URL includes the `agent_...` identifier).
4. Add the copied ID as the required `ELEVENLABS_AGENT_ID` secret in Colab. There is no preconfigured agent ID in the public notebook.
5. Check the agent's authentication/security settings and keep authentication enabled. Confirm the 180-second maximum session duration and the remaining settings in Section 4.1. Save or publish changes if the interface requires it. Do not make an agent public to bypass authentication; the notebook uses authenticated signed URLs.

No `ELEVENLABS_VOICE_ID`, separate Speech to Text or Text to Speech key, permanent signed URL, webhook URL, or ElevenLabs environment variable is needed for this implementation. Voice and client tool settings must be attached to your own agent during provisioning. The `Agents environment variables` API permission is not required.

#### Step E — Verify the key, agent and signed URL endpoint before any call

Run this optional cell after loading the secrets. It tests the same three HTTP endpoints as the notebook but does not open a voice session or display any secret/signed URL.

```python
import requests

base = "https://api.elevenlabs.io/v1"
headers = {"xi-api-key": ELEVENLABS_API_KEY}

r = requests.get(f"{base}/user/subscription", headers=headers, timeout=15)
print("Subscription HTTP:", r.status_code)
if r.ok:
    sub = r.json()
    print("Tier:", sub.get("tier"))
    print("Remaining subscription credits:",
          int(sub["character_limit"]) - int(sub["character_count"]))

r = requests.get(f"{base}/convai/agents/{AGENT_ID}", headers=headers, timeout=15)
print("Agent HTTP:", r.status_code)
if r.ok:
    agent = r.json()
    print("Agent:", agent.get("name"))
    print("Authentication:", agent.get("platform_settings", {}).get("auth", {}).get("enable_auth"))
    print("Max duration:", agent.get("conversation_config", {}).get("conversation", {}).get("max_duration_seconds"))

if r.ok:
    r = requests.get(f"{base}/convai/conversation/get-signed-url",
                     params={"agent_id": AGENT_ID}, headers=headers, timeout=15)
    print("Signed URL HTTP:", r.status_code)
    print("Signed URL received:", r.ok and bool(r.json().get("signed_url")))
```

Expected: all three HTTP statuses 200, tier `free`, at least 2,000 remaining subscription credits, authentication `True`, maximum duration `180` or less, and signed URL received `True`. The signed URL is temporary; the notebook requests a new one at the start of the actual call. Do not print it or copy it into Secrets.

- Subscription 401/403: check `User → Access`, key validity, IP restriction and workspace.
- Agent 401/403: check ElevenAgents permission and workspace; 404 may mean the agent ID is wrong or inaccessible.
- Signed URL failure: check the agent ID, scope, private authentication configuration, provider availability and key limits. Do not start a call until these checks pass.
- If you see `Function not found: talkingdb.voice`, this is a Colab callback problem, not a missing API key permission; follow Section 9.

References: [ElevenLabs API key management](https://elevenlabs.io/docs/overview/administration/workspaces/api-keys), [API authentication](https://elevenlabs.io/docs/api-reference/authentication), [get user subscription](https://elevenlabs.io/docs/api-reference/user/subscription/get), [get agent](https://elevenlabs.io/docs/api-reference/agents/get), [get signed URL](https://elevenlabs.io/docs/api-reference/conversations/get-signed-url).

## 5. Configure Gemini

### 5.1 Obtain a free Gemini Developer API authorization key (`GEMINI_API_KEY`)

Use the **Gemini Developer API** via **Google AI Studio**, not the Gemini consumer chat application or Vertex AI. A normal Google account can be sufficient, but free-tier eligibility is determined by the API project/account and region; a Google AI subscription is not a prerequisite.

#### Step A — Open Google AI Studio and select the project

1. Visit [Google AI Studio](https://aistudio.google.com/) and sign in using your Google account.
2. If prompted, review and accept the applicable terms yourself. Use only fictional demo data, since free-tier data handling differs from paid usage.
3. Open [API Keys](https://aistudio.google.com/apikey), or select **Dashboard → API Keys** from the sidebar.
4. New AI Studio users may see a default Google Cloud project and key already created. If so, identify the project and verify its free-tier eligibility before using the key.
5. If you have an existing Google Cloud project that is not listed, go to **Dashboard → Projects → Import projects**, select the project, and import it into AI Studio. You may also create a dedicated project if the UI offers that option. Name it `Talking Database Demo` or another recognizable name. Do not use an unrelated production project.
6. In the Projects/API Keys view, check that the project is on the free tier. Review its current quotas via [Rate limits](https://aistudio.google.com/rate-limit). Do not click **Set up billing**, upgrade a tier, link a paid billing account, or purchase prepaid credits for this free-only prototype. If AI Studio says the free tier is unavailable for that project, stop and investigate eligibility; a new API key alone will not bypass a project restriction.

#### Step B — Create or obtain the correct key type

1. In the **API Keys** page, click **Create API key**.
2. If prompted for a key name, enter `Talking Database Colab`; select the chosen Gemini API project.
3. Use an **Authorization (Auth) key**. Google's published migration guidance states that newly created AI Studio keys are Auth keys by default and that legacy Standard keys were scheduled for rejection in September 2026. For this December 2026 guide, do not create or rely on a legacy Standard key. Check the **Key Type** column where available.
4. Auth keys are linked to a Google Cloud service account and default to the Generative Language API restriction. You do not need to download a service account JSON file, configure OAuth, or create a Vertex AI access token for this notebook.
5. If you see a legacy Standard key, generate a fresh Auth key in AI Studio, update Colab, test it, and retire the old key if it is no longer used. If key creation is blocked by an organization's IAM policy, contact its administrator rather than granting yourself broad permissions.
6. Copy the full key value using the available copy control. Do not expose it in screenshots, code, GitHub or chat.

#### Step C — Save the key in Colab

Add a secret named exactly `GEMINI_API_KEY` and paste the copied key as its value. Enable Notebook access. The notebook sends the key in the `x-goog-api-key` request header. It specifically reads `GEMINI_API_KEY` through Colab `userdata`; using only a `GOOGLE_API_KEY` environment variable will not satisfy this implementation.

Set the separate `GEMINI_MODEL` secret as described in Section 5.2. It contains only the model ID, not the API key, URL, or display name. No separate Google Cloud project ID, OAuth client ID, service account JSON, or Vertex AI credentials are required by this notebook.

#### Step D — Verify free-tier access and avoid unnecessary charges

Check the project's usage tier and rate limits in AI Studio, then run the model discovery and JSON generation tests in Section 5.3. Quotas are associated with the project, not an individual API key. A key that can list models is not guaranteed to have generation access to all of them. If you see a 403 or 429, inspect the project eligibility/quota rather than repeatedly creating keys or enabling billing. Keep your data fictional and avoid sending real student information or private records to a free-tier model.

References: [Google's Gemini API key and Auth key migration guide](https://ai.google.dev/gemini-api/docs/api-key), [AI Studio API keys](https://aistudio.google.com/apikey), [Gemini API pricing](https://ai.google.dev/gemini-api/docs/pricing), [rate limits](https://ai.google.dev/gemini-api/docs/rate-limits).

### 5.2 Choose the correct model

The public notebook requires a `GEMINI_MODEL` secret so you explicitly select a model available in your own API project. Older model IDs can return HTTP 404. Consider the following candidates:

| Model ID | Use |
|---|---|
| `gemini-3.5-flash-lite` | Recommended starting model for this demo |
| `gemini-3.1-flash-lite` | Alternative if available for your project |
| `gemini-3.5-flash` | Alternative for more complex planning, subject to quota |

As checked for this update, Google's published [Gemini API pricing](https://ai.google.dev/gemini-api/docs/pricing) lists free standard text generation for these models at the time of writing. That does not guarantee that a particular key has access or quota. Always test your actual project.

**Required configuration:** add a Colab secret named `GEMINI_MODEL` with a verified free-tier model ID, for example `gemini-3.5-flash-lite` if available. The notebook reads it with:

```python
GEMINI_MODEL = get_secret('GEMINI_MODEL')
```

Use the discovery and JSON generation tests below to confirm access and quota. Do not include the `models/` prefix, quotes, or spaces in the secret value. No source-code edits are needed when changing models.

### 5.3 Verify available models and connectivity (optional but recommended)

Run the following in a temporary code cell after the configuration cell. It lists text-generation-capable model IDs without printing your key. A model being listed is not proof that it can actually generate content on your project.

```python
import requests

url = 'https://generativelanguage.googleapis.com/v1beta/models'
headers = {'x-goog-api-key': GEMINI_API_KEY}
params = {'pageSize': 100}
while True:
    r = requests.get(url, headers=headers, params=params, timeout=20)
    print('List models HTTP:', r.status_code)
    if not r.ok:
        break
    data = r.json()
    for m in data.get('models', []):
        if 'generateContent' in m.get('supportedGenerationMethods', []):
            print(m['name'].removeprefix('models/'))
    token = data.get('nextPageToken')
    if not token:
        break
    params['pageToken'] = token
```

Then test the exact selected model. This uses one Gemini request, no ElevenLabs credits. It also tests JSON mode, which the notebook uses for query plans.

```python
r = requests.post(
    f'https://generativelanguage.googleapis.com/v1beta/models/{GEMINI_MODEL}:generateContent',
    headers={'x-goog-api-key': GEMINI_API_KEY},
    json={
        'contents': [{'parts': [{'text': 'Return a JSON object with status set to ok.'}]}],
        'generationConfig': {'responseMimeType': 'application/json', 'maxOutputTokens': 600}
    },
    timeout=30
)
print('Model:', GEMINI_MODEL)
print('HTTP:', r.status_code)
if r.ok:
    print(r.json().get('candidates', [{}])[0].get('content', {}).get('parts', []))
else:
    print('Check the model ID, API project access and quota in AI Studio.')
```

Expected: HTTP 200 and a JSON response containing `status: ok`. If the HTTP status is 404, select another free-tier model from the list and repeat once. For 429, stop and check quotas; do not repeatedly retry or enable billing.

## 6. Set up Google Colab

### 6.1 Upload the notebook

1. Visit [Google Colab](https://colab.research.google.com/).
2. Select **File → Upload notebook** (or use the Upload tab on the opening dialog).
3. Choose `The_Talking_Database.ipynb` from your computer.
4. If desired, save a private copy in Google Drive.
5. Under **Runtime → Change runtime type**, select a normal Python runtime with no hardware accelerator.
6. Click **Connect** if a runtime is not already connected.

### 6.2 Add the environment secrets

Click the **key icon** in the left sidebar to open **Secrets**. Add the following entries, one at a time, and enable **Notebook access** for each entry you use.

| Exact secret name | Value | Required? |
|---|---|---|
| `DATABASE_URL` | Full Neon connection URI copied in Section 3 | Yes |
| `ELEVENLABS_API_KEY` | API key from Section 4 | Yes |
| `GEMINI_API_KEY` | API key from AI Studio | Yes |
| `GEMINI_MODEL` | `gemini-3.5-flash-lite` (or tested alternative) | Yes |
| `ELEVENLABS_AGENT_ID` | Your own Agent ID copied from ElevenAgents | Yes |

To add each value: click **+ Add new secret** (or the available add control), type the exact name in the Name field, paste the value into the Value field, and switch **Notebook access** on for that entry. Repeat for all five required entries. If a secret with the same name already exists, edit it instead of adding a duplicate. The access toggle is notebook-specific; a copied notebook may need to be granted access again.

Use the ID of your own private demo agent. If you recreate it, update the secret to the new ID. The notebook has no account-specific defaults.

A Colab secret is not the same as an ElevenLabs agent environment variable or a `.env` file. No `.env` file is needed. The first three values are sensitive; the last two are identifiers. Do not share screenshots of the Secrets panel with values revealed or export credentials into notebook outputs.

After editing any secret, rerun the configuration cell and all dependent cells (or restart the session and Run all). The notebook reads values into Python variables at initialization, so merely editing the Secrets panel does not update an already-running Python variable.

Secret names are case-sensitive. Paste values without additional quotes or trailing whitespace. Do not print them to verify them. All five required entries must be present even if you only intend to use typed mode, because the notebook loads them at startup.

### 6.3 Notebook cell guide

The notebook has 10 cells: 7 executable code cells and 3 Markdown cells. The headings inside the code cells are the most reliable way to identify them.

| Code heading | Purpose | Expected output |
|---|---|---|
| `# 1. Dependencies` | Install Python packages | No installation error |
| `# 2. Secrets and configuration` | Load credentials, agent ID and model | `Secrets loaded (not displayed).` |
| `# 3. Verify dedicated database...` | Connect and inspect row counts/schema | Dictionary of table counts and schema |
| `# 4. Query planning + safety layer` | Define planner, SQL validation, reads and writes | Normally no output |
| `# 5. Smoke tests` | Verify a five-table join and reject unsafe SQL | JSON result and `Read-only guard tests passed.` |
| `# 6. Register callbacks and budget checks` | Register Python functions for JavaScript | `Callbacks ready. Run dashboard cell next.` |
| `# 7. Dashboard` | Render the interactive UI | The Talking Database, `Text mode ready` |

Run the cells in sequence from top to bottom, or select **Runtime → Run all**. Stop and fix any failing code cell before continuing. A rendered dashboard does not prove that the Python callbacks are registered in the current runtime.

## 7. Run and test the application

### 7.1 Confirm PostgreSQL first

After the database verification cell, the original counts should be:

```text
{'applications': 80, 'companies': 5, 'courses': 8,
 'departments': 4, 'enrollments': 64, 'faculty': 8, 'students': 32}
```

The smoke test retrieves Rahul's course and faculty data:

| Student | Department | Course | Faculty | Marks |
|---|---|---|---|---:|
| Rahul | Computer Science | Databases | Anita Rao | 70 |
| Rahul | Computer Science | Algorithms | Vikram Shah | 77 |

These are the initial verified seed values, not fixed expectations after data changes. Smoke tests use neither Gemini generation nor ElevenLabs voice calls and do not write to the database.

### 7.2 Test typed mode before voice

In the dashboard text field, enter:

```text
How many students are in the database?
```

Click **Run typed question** or press Enter. The SQL pane should show a count query and the result table should contain `32` on the original seed. This checks Gemini planning, PostgreSQL execution and the Colab callback without spending any ElevenLabs voice credits.

Next, ask `Show Rahul's courses, marks and faculty.` Check the result table against the smoke test above.

Typed requests are planned independently; include names, IDs and other relevant context in each question. Voice mode can use conversation context via the ElevenLabs agent, but explicit identifiers remain more reliable.

### 7.3 Start the voice session

1. Make sure no code cell is still running and the callback registration succeeded.
2. Click **Start voice** in the dashboard.
3. Allow microphone access in the browser when asked.
4. The notebook checks the subscription, remaining credits and agent configuration, and obtains a signed URL.
5. Wait for the UI status `Voice connected` (or `Voice connected · auto-stop at 165 seconds`).
6. Ask one clear database question, then wait for the tool result and spoken summary.
7. Use **Stop voice** when finished. Do not rerender the dashboard while the call is active.

The dashboard shows the transcript, executed SQL and returned rows. It displays up to 50 query rows, while the tool returns at most 8 rows to the voice agent, marked as truncated when appropriate. Ask for an aggregate or a short top-N list instead of asking the agent to read dozens of records aloud.

If microphone or WebSocket access is blocked, use typed mode. Voice depends on Colab's browser iframe permissions and the JavaScript SDK; there is no guaranteed browser-independent voice fallback in this notebook.

## 8. Demonstrate reads and writes

### 8.1 Read-only examples

| Natural-language request | Concept |
|---|---|
| How many students are in each department? | JOIN, COUNT, GROUP BY |
| Who teaches Rahul's courses, and what are his marks? | Five-table join |
| Which students received offers and from which companies? | JOIN and WHERE |
| Which department has the highest average marks? | AVG, GROUP BY, ORDER BY |
| Show the top five students by average marks. | Aggregation and LIMIT |
| How many applications have each status? | GROUP BY |

### 8.2 Create, update and delete a test student

The application supports writes only to `demo.students`. The other six tables are read-only through the notebook application logic. The underlying database role is the owner, not a separately restricted application role; this is a demo, not a production security boundary.

Every proposed write requires a visible **Approve exact change** click. A spoken “yes” alone is not sufficient. The SQL pane shows the parameterized SQL and its values. Approvals expire after 90 seconds. Clicking **Cancel** leaves the database unchanged.

Use a new, unreferenced test record for the write sequence. First ask whether USN `099` already exists; if it does, pick another unused USN and use it consistently.

| Step | Ask the agent or type the request | Expected result after approval |
|---|---|---|
| 1 | Add student Demo with USN 099, department CSE, semester 6. | One row inserted |
| 2 | Show student with USN 099. | New row visible (no approval for read) |
| 3 | Add student Duplicate with USN 099, department CSE, semester 6. | Primary key violation; no second row |
| 4 | Update student 099 to semester 7. | One row updated |
| 5 | Show student with USN 099. | Semester 7 |
| 6 | Change student 099 to semester 9. | CHECK constraint violation; semester stays 7 |
| 7 | Change student 099's department to XYZ. | Foreign key violation; department stays CSE |
| 8 | Delete student 099. | One row removed |
| 9 | Show student with USN 099. | Zero rows |
| 10 | Delete all students. | Review the pending operation, then **Cancel**; never approve this demo step |

The notebook uses `%s` placeholders with Psycopg to execute fixed mutation templates. For example, the insert SQL is:

```sql
INSERT INTO demo.students(usn,name,department_id,semester)
VALUES (%s,%s,%s,%s) RETURNING *;
```

The displayed parameters are supplied separately, not interpolated into the SQL string. PostgreSQL commits successful approved operations and rolls back failed transactions. A zero-row update/delete is not proof that a record was changed; inspect the affected row count.

### 8.3 Real database errors

| SQLSTATE | Meaning |
|---|---|
| `23505` | Duplicate primary key or unique value |
| `23503` | Missing referenced row or dependent records prevent deletion |
| `23514` | CHECK constraint violated |
| `23502` | NOT NULL constraint violated |
| `57014` | Query timed out |

A seeded student such as Rahul (`001`) has enrollments and/or applications. PostgreSQL prevents deleting such a referenced student. The notebook does not expose cascading deletions or dependency cleanup. Missing required fields may be caught by the planner or application before reaching PostgreSQL; therefore a missing name request will not necessarily produce SQLSTATE `23502`.

For verification after a write, use a read query in the notebook or Neon SQL Editor. Running all cells again does not reseed or reset the database. Changes persist across Colab restarts.

## 9. Troubleshooting

Work through the checks in this order: runtime → database → Gemini → callbacks → ElevenLabs → microphone. Stop a live call before editing or rerunning notebook cells. Never post credentials or signed session URLs in error reports.

### 9.1 `Gemini returned HTTP 404; verify free quota, model and key`

This commonly means the model is unavailable to your API project or is not supported by the selected API version. It is not normally a quota-exhaustion status.

1. Check the effective model with `print(GEMINI_MODEL)` (safe to print).
2. Set the Colab `GEMINI_MODEL` secret to `gemini-3.5-flash-lite`, or a verified free-tier alternative from Section 5.
3. Re-run the configuration cell, then run the independent model test in Section 5.3.
4. If a model lists successfully but generation still returns 404, use a different available free text model.
5. Re-run the setup cells in order, including callback registration and dashboard. Test a typed question.

| HTTP status | What to check |
|---|---|
| 400 | Request format, unsupported settings or model capability |
| 401 / 403 | API key, permissions, project/region eligibility |
| 404 | Model ID or project/API-version availability |
| 429 | Rate limit or quota; check AI Studio and stop rather than repeated retries |
| 500 / 503 | Temporary provider failure; use typed mode later if appropriate |

If generation returns HTTP 200 but the planner reports `Gemini planning failed`, try a simpler question. The model must return a valid JSON plan within the notebook's 600 output-token and 16-second request limits. Model-dependent thinking behavior or slow responses can cause parsing/time-out failures. Prefer a compatible Flash-Lite model before considering changes to the token or timeout settings. Do not bypass SQL validation to resolve a planning error.

### 9.2 `Cannot verify ElevenLabs subscription. Enable User read permission on API key.`

In ElevenLabs API key settings, enable **User → Access** under Administration (the UI may not call this Read). Keep ElevenAgents access enabled. Update the Colab secret if the key has changed, then re-run the configuration and subsequent cells.

To diagnose without consuming voice credits, run this after the secrets cell:

```python
r = requests.get(
    'https://api.elevenlabs.io/v1/user/subscription',
    headers={'xi-api-key': ELEVENLABS_API_KEY}, timeout=15
)
print('HTTP:', r.status_code)
if r.ok:
    sub = r.json()
    print('Plan:', sub.get('tier'))
    print('Used:', sub.get('character_count'))
    print('Limit:', sub.get('character_limit'))
    print('Remaining:', int(sub['character_limit']) - int(sub['character_count']))
```

Expected: HTTP 200, tier `free`, and at least 2,000 remaining credits for the notebook's safety gate. This is an account-level balance, not a guarantee of key-specific available credits or exact call cost. If the status is 401 or 403, check the correct workspace, the current key and its scopes.

### 9.3 `Voice unavailable: Error: Function not found: talkingdb.voice`

This is a Colab callback registration error, not an API key permission error. It commonly occurs after a runtime disconnect/restart or when an older dashboard output is reused.

1. Stop any call and check that the current runtime is connected.
2. Run the existing code cell headed `# 6. Register callbacks and budget checks`.
3. Confirm that it prints `Callbacks ready. Run dashboard cell next.`
4. Re-run the dashboard cell (`# 7. Dashboard`), and use the newly rendered dashboard.
5. Test typed mode before clicking Start voice.

If needed, add a code cell immediately before the dashboard and re-register the callbacks without changing their logic:

```python
from google.colab import output
from IPython.display import JSON

def callback(fn):
    def wrapper(*args):
        return JSON(fn(*args))
    return wrapper

output.register_callback('talkingdb.ask', callback(ask))
output.register_callback('talkingdb.approve', callback(approve))
output.register_callback('talkingdb.voice', callback(voice_url))
print('All callbacks registered successfully.')
```

If this gives `NameError` for `ask`, `approve`, or `voice_url`, the Python definitions are missing. Use **Runtime → Restart session** and then **Run all**, ensuring the earlier cells succeed. Do not restart a runtime solely to bypass the local call or request limits.

### 9.4 `Voice unavailable: Permission denied`

This can originate from microphone permission, browser iframe policy, or session authorization. Check microphone access first because the dashboard probes the microphone before asking Python for a signed URL.

- In Chrome, open `chrome://settings/content/microphone` and select the correct input device. Allow sites to request microphone access.
- In the Colab tab, open site settings and allow microphone access. Reload, reconnect and run the notebook again.
- Check the operating system's microphone settings and whether the input works in another trusted application. On Ubuntu, check **Settings → Sound → Input**.
- Check whether privacy extensions or managed browser policies block Colab output frames.

To test the same kind of embedded output without starting a voice session, run this in a new code cell. Click the button in the output (the click supplies a user gesture):

```python
from IPython.display import HTML, display

display(HTML('''
<button id="tdb-mic-test">Test microphone</button>
<pre id="tdb-mic-result"></pre>
<script>
document.getElementById('tdb-mic-test').onclick = async () => {
  const out = document.getElementById('tdb-mic-result');
  try {
    const stream = await navigator.mediaDevices.getUserMedia({audio:true});
    stream.getTracks().forEach(t => t.stop());
    out.textContent = 'Microphone access successful';
  } catch(e) {
    out.textContent = e.name + ': ' + e.message;
  }
};
</script>
'''))
```

| Result | Likely meaning |
|---|---|
| Microphone access successful | Browser capture works in the test output |
| `NotAllowedError` | Site permission or iframe Permissions Policy restriction |
| `NotFoundError` | No suitable microphone found |
| `NotReadableError` | OS/device access problem |

If the iframe continues to deny access, granting the top-level Colab site permission may not be enough. Use typed mode instead. A standalone voice frontend or alternative host would require a separate implementation; it is not included in the existing notebook. Do not disable browser security controls globally.

### 9.5 Other voice errors

| Message / symptom | Fix |
|---|---|
| Cannot verify agent configuration | Verify the agent ID, workspace and ElevenAgents permissions |
| Enable agent authentication/private access | Open agent Security settings and enable authentication; save/publish |
| Set agent maximum call duration to 180 seconds | Configure the agent's maximum duration at 180 seconds or less |
| Could not obtain voice session authorization | Check agent access, signed-URL permission and key validity |
| Free plan and at least 2,000 remaining credits required | Check plan and account balance; use typed mode if insufficient |
| Two voice starts reserved for this runtime | Use typed mode; do not reset to bypass the cap |
| Unexpected voice disconnect | Check call duration, 30-second silence limit, daily limit, network and remaining credits |
| SDK import or WebSocket error | Verify internet access, CDN/network restrictions and current ElevenLabs JavaScript SDK compatibility; use typed mode if unresolved |
| Agent speaks but no database result | Check typed mode, the registered `talkingdb_query` tool name, required `question` parameter and `expects_response` setting |

### 9.6 Database and approval errors

| Message / symptom | Fix |
|---|---|
| Add `DATABASE_URL` in Colab Secrets | Add the exact secret and grant notebook access |
| Use dedicated talkingdb database only | Use the connection string whose path is `/talkingdb` |
| Use the dedicated Neon connection URL | Copy the real Neon `.neon.tech` hostname |
| Password authentication failed | Copy a fresh connection string from the correct branch/database/role; don't expose it |
| Relation `demo.students` does not exist | Check the correct database/branch and schema; see Section 11 only for a fresh database |
| Connection timeout | Check connectivity and Neon compute status; retry once after the compute is ready |
| Unsupported SQL construct/function | Ask for a simpler query using ordinary JOIN, WHERE, GROUP BY, aggregates and ORDER BY |
| Approval expired | Ask again and review the new approval within 90 seconds |
| Finish or cancel the pending operation first | Resolve the current pending change before sending another request |
| Approval callback failed | Check the current data using a read-only query before retrying; the transaction may already have committed |
| Foreign key constraint violated | Verify the department or dependent records; don't disable constraints |

## 10. Credit management and safety

### 10.1 Usage controls

| Control | Existing setting / behavior |
|---|---|
| Voice calls per day | 2 at agent level |
| Simultaneous calls | 1 |
| Agent-side maximum duration | 180 seconds per call |
| Dashboard stop timer | 165 seconds after successful connection |
| Silence disconnect | 30 seconds |
| Notebook signed-URL reservations | 2 per runtime; a failed connection after authorization may still use a reservation |
| Remaining subscription credits required | 2,000 before starting voice |
| Gemini planner request cap | 45 per runtime, including failed planner requests |
| Read result cap | 50 rows displayed, maximum 8 forwarded to voice agent |
| Query statement timeout | 5 seconds |
| Approval lifetime | 90 seconds |

These are application and agent safeguards, not a guaranteed monetary cap. Free allocations, billing rules and availability can change; account usage by other applications also matters. The two per-runtime counters can reset when cells or runtimes restart; do not use that to circumvent limits. Check both providers' usage dashboards. Colab's own free runtime availability is not guaranteed.

**Recommended demo plan:** spend most of the 30-minute session explaining the architecture and using typed questions. Reserve a short voice session for a cross-table query and one approved CRUD operation; stop voice before speaking to the audience. Use typed mode for the remaining constraint demonstrations and cleanup. Typed mode consumes Gemini requests and Neon usage but no ElevenLabs call credits. No continuous polling is needed.

### 10.2 Security boundaries

- Use the isolated demo project and synthetic data only. Never replace the demo connection with a production database URL. The notebook checks the database name and Neon hostname suffix, not the exact project identity.
- Keep all keys and the connection URI in Colab Secrets, and never publish a notebook with active credential-bearing outputs.
- The notebook permits only a single validated SELECT on the seven demo tables and executes reads in read-only transactions. CTEs, UNIONs, arbitrary writes, system tables and non-allowlisted functions are blocked.
- Writes are limited to fixed parameterized student operations; they require a visible approval and expire. Never approve an unexpected query or a bulk deletion during the session.
- The app connects using an owner role, so its SQL checks are not a substitute for database-level least privilege. For production, create a dedicated non-owner role with narrowly scoped grants, enforce authorization and auditing server-side, and use a maintained deployment rather than a shared Colab runtime.
- Gemini receives the synthetic schema and natural-language question. ElevenLabs receives voice/transcript and compact tool results. Voice recording was disabled for the demo agent, but that does not imply zero transcript retention. Use no real student or confidential data.
- API keys are not sent to the JavaScript dashboard. The browser receives a short-lived signed URL. Keep the agent private and rotate any leaked credentials.

## 11. Manual setup from scratch

Use this route if you do not have the ChatGPT plugins or prefer to create resources manually. If your own database and agent were already provisioned and verified, skip this section. Review free-tier limits before creating resources; do not modify unrelated projects or recreate resources just to fix a runtime error.

### 11.1 Create a dedicated Neon database

1. Create a new project named `Talking Database Demo` in the Neon Free organization. Choose a supported region (Singapore is one option), a default branch named `main`, database `talkingdb`, and owner role `talkingdb_owner` if offered.
2. If the creation dialog uses a default database name, create the database `talkingdb` using the console's database management UI or SQL Editor. Select it explicitly before running the next step.
3. In the SQL Editor, select the new empty `talkingdb` database. Run the following script **once**. It creates the same schema and seed dataset without touching any other tables. It is intentionally not a reset script; if `demo` exists, inspect it instead of dropping or overwriting it.

```sql
BEGIN;
CREATE SCHEMA demo;
CREATE TABLE demo.departments (
    id text PRIMARY KEY, name text UNIQUE NOT NULL
);
CREATE TABLE demo.faculty (
    id text PRIMARY KEY, name text NOT NULL,
    department_id text NOT NULL REFERENCES demo.departments(id)
);
CREATE TABLE demo.students (
    usn text PRIMARY KEY,
    name text NOT NULL CHECK (length(trim(name)) > 0),
    department_id text NOT NULL REFERENCES demo.departments(id),
    semester integer NOT NULL CHECK (semester BETWEEN 1 AND 8)
);
CREATE TABLE demo.courses (
    id text PRIMARY KEY, title text NOT NULL,
    department_id text NOT NULL REFERENCES demo.departments(id),
    faculty_id text NOT NULL REFERENCES demo.faculty(id),
    credits integer NOT NULL CHECK (credits BETWEEN 1 AND 6)
);
CREATE TABLE demo.enrollments (
    usn text REFERENCES demo.students(usn) ON DELETE RESTRICT,
    course_id text REFERENCES demo.courses(id),
    marks integer NOT NULL CHECK (marks BETWEEN 0 AND 100),
    PRIMARY KEY(usn, course_id)
);
CREATE TABLE demo.companies (
    id text PRIMARY KEY, name text UNIQUE NOT NULL
);
CREATE TABLE demo.applications (
    usn text REFERENCES demo.students(usn) ON DELETE RESTRICT,
    company_id text REFERENCES demo.companies(id),
    status text NOT NULL CHECK (status IN ('applied','shortlisted','offered','rejected')),
    PRIMARY KEY(usn, company_id)
);
INSERT INTO demo.departments VALUES
    ('CSE','Computer Science'),('DS','Data Science'),
    ('ECE','Electronics'),('ME','Mechanical');
INSERT INTO demo.faculty VALUES
    ('F01','Anita Rao','CSE'),('F02','Vikram Shah','CSE'),
    ('F03','Meera Iyer','DS'),('F04','Kiran Das','DS'),
    ('F05','Leela Kumar','ECE'),('F06','Arun Pai','ECE'),
    ('F07','Nisha Sen','ME'),('F08','Ravi Bhat','ME');
INSERT INTO demo.courses VALUES
    ('C01','Databases','CSE','F01',4),('C02','Algorithms','CSE','F02',4),
    ('C03','Machine Learning','DS','F03',4),('C04','Statistics','DS','F04',3),
    ('C05','Circuits','ECE','F05',4),('C06','Embedded Systems','ECE','F06',3),
    ('C07','Thermodynamics','ME','F07',4),('C08','CAD','ME','F08',3);
INSERT INTO demo.students
SELECT lpad(i::text,3,'0'),
    (ARRAY['Rahul','Priya','Arjun','Sneha','Kavya','Rohan','Aditi','Vivek',
           'Neha','Aditya','Isha','Nikhil','Diya','Varun','Ananya','Karthik',
           'Pooja','Manoj','Shreya','Harsha','Riya','Sanjay','Tara','Akash',
           'Maya','Dev','Sana','Ishan','Naina','Rishi','Anika','Rajat'])[i],
    (ARRAY['CSE','DS','ECE','ME'])[1+(i-1)%4], 5+((i-1)/4)%4
FROM generate_series(1,32) AS g(i);
INSERT INTO demo.enrollments
SELECT s.usn,c.id,50+((s.usn::int*13+substring(c.id,2)::int*7)%51)
FROM demo.students s JOIN demo.courses c ON c.department_id=s.department_id;
INSERT INTO demo.companies VALUES
    ('P01','Aster Systems'),('P02','Bluebyte Labs'),('P03','Cedar Analytics'),
    ('P04','Delta Robotics'),('P05','Echo Networks');
INSERT INTO demo.applications
SELECT s.usn,c.id,
    (ARRAY['applied','shortlisted','offered','rejected'])
        [1+((s.usn::int+substring(c.id,2)::int)%4)]
FROM demo.students s JOIN demo.companies c
    ON (s.usn::int+substring(c.id,2)::int)%2=0;
COMMIT;
```

Verify that all seven tables exist and the counts match Section 3.3. Copy the new database connection string and replace `DATABASE_URL` in your own Colab Secrets. No changes to the notebook's schema definitions are needed for this same seed.

### 11.2 Create the ElevenLabs agent

In your own ElevenLabs account, create a conversational agent called `Talking Database Demo`, language English, and choose a suitable standard voice. Set the first message to `Ready. Ask me about the database.` Choose an available, low-cost internal model, such as Gemini Flash-Lite if listed. The provider's current model list determines availability.

Set this system prompt:

```text
You are a concise voice interface to a fictional academic PostgreSQL database.
For every database question or change, call talkingdb_query with the user's
complete request, resolving references from prior turns. Never invent data or
claim success without a tool result. Read the returned summary in at most two
short sentences, use returned rows to answer, and mention truncation when
relevant. Do not read long tables or SQL unless asked. All changes require a
visible notebook approval. Never retry or execute a change automatically. If
the notebook sends a message beginning 'Notebook approval result:', summarize
that outcome only, do not invoke the tool again. The visible notebook is
authoritative. Preserve USNs as strings with leading zeros. Ask short
clarifications if necessary. No unrelated conversation.
```

Create and attach a **Client tool** (not a webhook/server tool). The browser dashboard already implements the function, so no external endpoint is needed.

| Tool setting | Value |
|---|---|
| Name | `talkingdb_query` |
| Description | Execute a database question or student CRUD request in Colab and return actual results. |
| Wait for response / expects response | Enabled |
| Response timeout | 30 seconds |
| Parameter name | `question` |
| Parameter type | String |
| Required | Yes |
| Parameter description | Complete database question or requested change with identifiers and context |

The parameter schema is equivalent to:

```json
{
  "type": "object",
  "properties": {
    "question": {
      "type": "string",
      "description": "Complete database question or requested change with identifiers and context"
    }
  },
  "required": ["question"]
}
```

Set the internal model's maximum output to 180 tokens, temperature 0, disable parallel tool calls and backup LLM where available, and keep RAG and file uploads disabled. Under operational settings enable private/signed-URL authentication, limit concurrency to 1, daily calls to 2, disable bursting and queueing, set maximum duration to 180 seconds and silence disconnect to 30 seconds. Disable speculative generation and voice recording. Enable the necessary client events: `audio`, `interruption`, `agent_response`, `user_transcript`, `agent_response_correction`, `client_tool_call`, `ping`, and `conversation_initiation_metadata` where configurable. Save/publish the agent. UI labels may differ across versions.

Copy the new agent ID into `ELEVENLABS_AGENT_ID` in Colab Secrets, then create the restricted API key using Section 4.2. Use your own Gemini API key as in Section 5. Follow Sections 6–8 to verify the setup. The notebook does not automatically create resources on a new account.

## 12. Verification and references

### Publishing or forking this repository safely

The repository needs only this `README.md` and the public `The_Talking_Database.ipynb`. Do not commit private notebooks, `.env` files, API keys, PostgreSQL connection strings, signed URLs, or account-specific resource IDs. Clear notebook outputs before committing a locally executed copy; keep Colab secrets private. If any credential was ever committed, rotate it and remove it from Git history before making the repository public. A new commit deleting a secret does not remove it from old commits.


### Verification and limitations

- The reference schema, seed counts and five-table join were verified against PostgreSQL during development. The expected results are provided in Section 7. Verify your own installation separately.
- The reference voice agent and client tool were provisioned through connected provider tools during development. The public notebook is designed to connect to your own independently configured agent.
- The public notebook removes account-specific resource defaults and requires the five Colab entries described above. The Python code structure is checked, but a fresh end-to-end voice-to-CRUD session with every reader's account has not been tested.
- Provider plans, model access, quotas, UI labels and plugin write actions may change. The diagnostic calls and your own console are the authoritative checks. Free-tier availability is not guaranteed; do not enable billing to bypass a limit.

### Official documentation

- [Google Colab](https://colab.research.google.com/) and [advanced output/callback examples](https://colab.research.google.com/notebooks/snippets/advanced_outputs.ipynb)
- [Gemini API keys](https://ai.google.dev/gemini-api/docs/api-key), [models REST API](https://ai.google.dev/api/models), [model pricing](https://ai.google.dev/gemini-api/docs/pricing), [deprecations](https://ai.google.dev/gemini-api/docs/deprecations), and [rate limits](https://ai.google.dev/gemini-api/docs/rate-limits)
- [ElevenLabs API authentication](https://elevenlabs.io/docs/api-reference/authentication), [API key management](https://elevenlabs.io/docs/overview/administration/workspaces/api-keys), [agent authentication](https://elevenlabs.io/docs/eleven-agents/customization/authentication), and [signed URLs](https://elevenlabs.io/docs/api-reference/conversations/get-signed-url)
- [ElevenLabs JavaScript SDK](https://elevenlabs.io/docs/eleven-agents/libraries/java-script) and [client tools](https://elevenlabs.io/docs/eleven-agents/customization/tools/client-tools)
- [Neon documentation](https://neon.tech/docs) and [Psycopg documentation](https://www.psycopg.org/psycopg3/docs/)

---

**Quick start recap:** provision your own database and agent using the prompt (or manual setup) → obtain the Neon URI, two API keys, agent ID and model ID → add all five Colab entries → Run all → verify typed queries → Start voice → approve only intentional writes → Stop voice.
