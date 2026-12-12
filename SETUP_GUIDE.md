# The Talking Database — Quick Setup Guide

Talk to a real PostgreSQL database, retrieve data across related tables, and add, update or delete student records using voice or text.

**You need:** your own [ChatGPT](https://chatgpt.com/), [Neon](https://console.neon.tech/), [ElevenLabs](https://elevenlabs.io/) and Google accounts. Use existing free service allowances. No local installation, GPU, Docker or hosting is required.

## 1. Download the two project files

- [The_Talking_Database.ipynb](The_Talking_Database.ipynb) — the application.
- [README.md](README.md) — full instructions, database schema, seed data and agent configuration.

## 2. Set up the database and voice agent with one prompt

1. In ChatGPT, open the [Plugin Directory](https://chatgpt.com/plugins).
2. Search for **Neon** and **ElevenLabs**. Install/connect both official plugins and sign in using your own accounts.
3. Start a chat that supports both plugins, select them if needed, and attach **README.md** and **The_Talking_Database.ipynb**.
4. Copy and paste this prompt:

```text
Set up The Talking Database using my connected Neon and ElevenLabs plugins.
Read both attached files and execute the exact setup in README Section 11.
Create a dedicated Neon project with database talkingdb, schema demo, seven
related tables and 201 fictional records. Verify the counts and five-table
JOIN. Create a private ElevenLabs agent with the talkingdb_query client tool,
required system prompt, authentication and credit-saving limits from the README.
Use only existing free allowances. Do not upgrade plans, modify unrelated
resources, create duplicates or start voice calls. Respect required approvals
and ask if the target account is unclear. Verify the saved configuration and
report actual resource IDs, results and any incomplete steps. Guide me to
obtain my own credentials and configure the five Colab Secrets. Never request
or display passwords, API keys, signed URLs or connection strings in chat.
```

Review and approve the requested creation actions. ChatGPT should provision the database, seed data, voice agent and client tool directly in your accounts, where the plugins support those actions. Check its completion report before continuing.

**No plugins?** Follow [README Section 11 — Manual setup from scratch](README.md#11-manual-setup-from-scratch). Plugin availability and write permissions vary by account; ChatGPT access itself may require an eligible plan. If only one plugin works, set up the other service manually.

## 3. Collect your five Colab Secrets

### A. Neon — database connection string

1. Open [Neon Console](https://console.neon.tech/) and select your newly created **Talking Database Demo** project.
2. Click **Connect**. Select branch `main`, database `talkingdb`, and the demo role reported by ChatGPT (normally `talkingdb_owner`).
3. Copy the complete PostgreSQL connection string, including its SSL options. Save it as `DATABASE_URL`. This is not a Neon management API key.

### B. Google AI Studio — Gemini API key and model

1. Open [Google AI Studio API Keys](https://aistudio.google.com/apikey). Sign in with your Google account.
2. Select or create a free-tier project. Click **Create API key**, using an **Auth key** where offered. Copy it as `GEMINI_API_KEY`.
3. Check [rate limits](https://aistudio.google.com/rate-limit) and [pricing](https://ai.google.dev/gemini-api/docs/pricing). Choose a supported free-tier text-generation model. Try `gemini-3.5-flash-lite` if available to your project; enter its exact model ID as `GEMINI_MODEL` (without `models/`). If unavailable, use the model-listing and generation test in [README Section 5](README.md#5-configure-gemini).

Do not enable paid billing for this free-only demo.

### C. ElevenLabs — API key and Agent ID

1. Open [ElevenAgents](https://elevenlabs.io/app/agents). Select your own **Talking Database Demo** agent. Copy its `agent_...` identifier as `ELEVENLABS_AGENT_ID`.
2. Open [API Keys](https://elevenlabs.io/app/settings/api-keys). Create a restricted API key named `Talking Database Colab` with these settings:

   | Setting | Select |
   |---|---|
   | Restrict Key | On |
   | ElevenAgents | Write |
   | User (Administration) | Access |
   | All other endpoint permissions | No Access |
   | Per credit refresh period | 5,000-credit cap if available and sufficient |
   | Restrict by IP address | Off (Colab IPs can change) |
   | Auto-disable if leaked | On |

3. Copy the generated key as `ELEVENLABS_API_KEY`. Separate speech-to-text and text-to-speech permissions are not needed. Confirm the agent requires authentication, has a maximum call duration of 180 seconds and has the `talkingdb_query` client tool attached.

Keep all keys private. Do not commit them to GitHub, share them in ChatGPT, or paste them directly into notebook code.

## 4. Open and configure Google Colab

1. Visit [Google Colab](https://colab.research.google.com/) → **File → Upload notebook** → select `The_Talking_Database.ipynb`. A standard CPU runtime is sufficient.
2. Click the **key icon (Secrets)** in the left sidebar. Add the following five entries using **Add new secret**:

   | Name | Value |
   |---|---|
   | `DATABASE_URL` | Your full Neon PostgreSQL URI |
   | `GEMINI_API_KEY` | Your Google AI Studio key |
   | `GEMINI_MODEL` | Your verified free-tier Gemini model ID |
   | `ELEVENLABS_API_KEY` | Your restricted ElevenLabs API key |
   | `ELEVENLABS_AGENT_ID` | Your own voice agent ID |

3. Enable **Notebook access** for all five entries. Names are case-sensitive. Paste values without surrounding quotes.
4. Connect the runtime and select **Runtime → Run all**. Confirm the database smoke tests pass and `Callbacks ready. Run dashboard cell next.` appears before using the dashboard.

## 5. Test the application

First, use **Run typed question** on the dashboard. This does not consume ElevenLabs voice credits.

| Try asking | Expected result for a fresh database |
|---|---|
| How many students are in the database? | 32 students |
| Who teaches Rahul's courses and what are his marks? | Anita Rao — Databases — 70; Vikram Shah — Algorithms — 77 |
| Which students received placement offers? | Real results from related tables |
| Add a student named Alex with USN 099, CSE, semester 6. | Proposed INSERT; click **Approve exact change** to save |
| Change student 099 to semester 7. | Proposed UPDATE; approval required |
| Delete student 099. | Proposed DELETE; approval required |

Once typed mode works, click **Start voice**, allow microphone access, ask a short question and click **Stop voice** when done. The notebook requires an ElevenLabs Free account with at least 2,000 remaining subscription credits. It limits voice starts to two per runtime; the agent is configured for two calls per day, three minutes per call and a 30-second silence disconnect. Actual charges and availability depend on provider allowances; free usage is not guaranteed.

Reads work across all seven tables; writes are restricted to the students table and need explicit notebook approval. Use fictional demo data only, never a production database.

## Quick troubleshooting

| Error | What to do |
|---|---|
| Gemini HTTP 404 | Verify the model is available to your key; update `GEMINI_MODEL`, restart and run all. See README Section 5. |
| Gemini HTTP 429 | Check free quota/rate limits; wait for the relevant quota reset instead of enabling billing. |
| Cannot verify ElevenLabs subscription | Enable **User → Access** on the ElevenLabs key, update the secret and restart. |
| Function not found: talkingdb.voice | Rerun notebook code section 6 (callbacks), then section 7 (dashboard), or restart and Run all. |
| Voice unavailable: Permission denied | Allow microphone access in browser settings. If Colab's iframe blocks it, use typed mode and see README Section 9. |
| Database connection or schema error | Verify the dedicated `talkingdb` URI and the provisioning report. Do not reseed or overwrite existing data blindly. |

For full instructions, exact SQL, agent configuration, diagnostics and manual setup, see [README.md](README.md). The quick-start route depends on available plugins and must be verified with your own credentials and browser; a successful provisioning report does not prove live voice integration works.
