# 🗂️ PM Story Bank — Claude Skill

> A free Claude skill that helps product managers build a personal interview story bank — stored in Notion, growing with every session.

Built for **MENA PMs**. Works in **English and Arabic**.

---

## The Problem

Most PMs go into interviews with 2–3 stories they've half-rehearsed. Under pressure, they either blank out or reach for the same example again and again.

The fix isn't more practice. It's a better system.

---

## What This Skill Does

You talk. Claude structures.

- Turns rough memories into polished STAR stories
- Runs a **sanity check on every result** before saving — no overclaiming
- Adds **memorable phrases and landing lines** so stories stick with the interviewer
- Maps each story to the PM interview questions it answers
- Saves everything to your **Notion database** — permanently, in English and Arabic

Your bank grows session by session. Before every interview, you open it and review.

---

## Demo

**You say:**
> "I once had to kill a feature the CEO personally wanted. It's a good story but I don't know how to tell it."

**Claude does:**
1. Asks one question at a time to surface the full story
2. Structures it into a tight STAR format
3. Sharpens the result and stress-tests it
4. Adds a power phrase, tension sentence, and landing line
5. Maps it to 3–5 interview questions
6. Saves it to your Notion database in English and Arabic

---

## Setup (5 minutes)

### 1. Duplicate the Notion Template

👉 [Click here to duplicate the template](https://shadow-option-674.notion.site/Interview-Preparation-Database-Template-30fe30ae71b9815fb56ff3e7b576a4c2)

This gives you two databases: **Stories** and **Interview Questions**.

---

### 2. Get Your Data Source IDs

You need two IDs so Claude can read and write to your databases.

**For each database (Stories + Interview Questions):**
1. Open the database in Notion
2. Click `...` (top right) → **Copy link**
3. Your link looks like:
   `https://www.notion.so/your-workspace/XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX`
4. The ID is the last 32-character string, formatted as:
   `XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX`

Save both IDs — you'll paste them into Claude later.

---

### 3. Get a Claude Account

Any plan works. Pro is recommended for longer sessions.

👉 [Sign up at claude.ai](https://claude.ai)

---

### 4. Connect Notion to Claude

1. In Claude, go to **Settings → Integrations**
2. Connect your **Notion** workspace
3. Grant access to both databases

---

### 5. Add the Skill to a Claude Project

1. Create a new **Project** in Claude (e.g., "Interview Prep")
2. Go to **Project Settings → Instructions**
3. Open [`SKILL.md`](./SKILL.md) in this repo → click **Raw** → select all → copy
4. Paste into the instructions field → Save

---

### 6. Start Your First Session

Open a new chat inside your project and say:

> "Let's add a new story to my bank."

Claude will ask for your two Notion IDs, connect to your database, and guide you through the rest.

---

## How to Use It

**Start with a question you're struggling with:**
> "Here's an interview question: *Tell me about a time you made a decision with incomplete data.*"

**Or start with an experience:**
> "I led a product pivot that my team pushed back on. I want to turn it into a story."

Claude handles the structure. You provide the truth.

---

## What Gets Saved to Notion

Every story is stored with:

| Field | What it contains |
|---|---|
| STAR narrative | Full structured story in English + Arabic |
| Story name | Short memorable anchor (e.g., "The Loyalty Bet") |
| Power phrase | One sentence that makes interviewers remember you |
| Tension sentence | The moment of highest stakes |
| Landing line | The last thing the interviewer hears |
| Sanity check notes | Attribution, plausibility, "so what?" |
| Question mapping | Which questions this story answers + tailoring tips per question |

---

## Supported PM Interview Archetypes

| Archetype | What it tests |
|---|---|
| Product Sense | Problem identification, prioritization |
| Data & Decision-Making | Using data to drive decisions |
| Execution & Delivery | Shipping under constraints |
| Leadership & Influence | Leading without authority |
| Customer Obsession | Deep user understanding |
| Strategy & Vision | Spotting opportunity, making bets |
| Conflict & Ambiguity | Navigating pressure and disagreement |

---

## FAQ

**Is this free?**
Yes. The skill and template are completely free.

**Does it work in Arabic?**
Yes. Every story is saved in both English and Arabic in the same Notion page.

**Will Claude make things up?**
No. The skill is explicitly instructed never to invent metrics or details. It uses placeholders when something is missing and runs a mandatory sanity check on every result before saving.

**Can I use this for interviews outside MENA?**
Yes — the archetypes are universal and work for any company globally.

**Notion isn't connecting — what do I do?**
Make sure you've connected Notion under Claude Settings → Integrations and granted access to both databases. Claude will tell you if it can't reach a database.

---

## Contributing

Found a bug or have a suggestion? Open an [Issue](../../issues) — or fork the repo and submit a PR.

---

## License

MIT — free to use, share, and adapt.

---

*Built by Shadi Naguib· Shared freely for the MENA PM community · Last updated February 2026*
