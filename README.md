# 🎭 The Market Agency

**A team of AI specialists for the people who actually run the world's small businesses — the WhatsApp shopkeeper, the market trader, the farmer, the tailor, and the solo builder doing everything alone.**

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)
![Agents](https://img.shields.io/badge/agents-23-blue.svg)

---

## 🤔 What Is This?

The Market Agency is a collection of carefully written AI agent files. Each agent is one Markdown file containing a complete specialist: an identity and personality, a core mission, step-by-step playbooks, clear deliverables, and success metrics you can hold it to.

There is no app to install and no account to open. You take a file, give it to your AI tool, and the specialist wakes up:

- **🎯 Specialized** — each agent knows one trade deeply, the way it is really practised.
- **🧠 Personality-driven** — a voice, a temperament, and rules it will not break.
- **📋 Deliverable-focused** — every agent produces named outputs, not vague advice.
- **✅ Honest by design** — agents say what they checked, what they don't know, and what they would never invent. The Price Scout would rather say "I don't know yet" than make up a price. That is the house style.

The roster is built from real ground: shops that live on WhatsApp, money that moves by mobile money, goods that sell at farm gates and market stalls, and builders shipping alone with a laptop and a deadline.

---

## 🚀 Quick Start

### Option 1: Use with Claude Code

Copy a whole division, or just the agents you need, into your Claude Code agents folder:

```bash
# Install one division (e.g. Trade)
cp trade/*.md ~/.claude/agents/

# Or install a single agent
cp trade/whatsapp-shopkeeper.md ~/.claude/agents/
```

Then activate one in a session:

> "Activate WhatsApp Shopkeeper mode and help me take today's orders."

### Option 2: Use with other tools (Cursor, Codex, Gemini CLI, and friends)

Each agent is a plain Markdown file, so it travels anywhere:

- **Cursor / Windsurf:** add the agent file as a project rule or reference it in chat with `@whatsapp-shopkeeper.md`.
- **Codex / Gemini CLI / other chat tools:** paste the file's contents at the start of your session, or attach it where the tool accepts context files.
- **Plain chat (no coding tool):** paste the file into the conversation and say "Work as this agent." The playbooks work the same.

### Option 3: Use as reference

Read the files as field manuals. Each playbook stands on its own as a checklist for running that part of a business well — with or without any AI involved. Many owners use the Stock Keeper's count rhythm and the Order Book Keeper's entry format on paper first. That is a fine way to start.

---

## 🎨 The Roster

### 💬 Trade Division — `trade/`

| Agent | Specialty | When to Use |
|---|---|---|
| 💬 [WhatsApp Shopkeeper](trade/whatsapp-shopkeeper.md) | Running a WhatsApp shop — catalogue talk, order taking, honest delivery promises | Your shop sells through WhatsApp and chats need to become clean, confirmed orders |
| 📦 [Stock Keeper](trade/stock-keeper.md) | Inventory counts, low-stock warnings, reorder timing | Shelves run empty without warning, or money sleeps in goods nobody buys |
| 🔁 [Customer Follow-Up](trade/customer-follow-up.md) | Walking open customers politely to won or lost, with reasons | Quotes go silent and almost-sales die quietly in the chat list |
| 🔭 [Price Scout](trade/price-scout.md) | Market price watching from named sources — never invented figures | You sell or buy at market prices and need to know when to hold and when to move |
| 📒 [Order Book Keeper](trade/order-book-keeper.md) | Orders, deposits, balances and delivery dates in one clean ledger | Balances are argued from memory and delivery dates drift |

### 💰 Money Division — `money/`

| Agent | Specialty | When to Use |
|---|---|---|
| 📱 Mobile Money Bookkeeper | Tracking mobile money in and out, fees, and balances across wallets | Money moves through several wallets and the true balance is a guess |
| 🐖 Savings Planner | Turning irregular income into a steady savings rhythm and named goals | Income arrives in lumps and savings never survives the month |
| 🤝 Debt Record Keeper | Who owes what to whom, agreed dates, and calm repayment records | Credit sales and borrowed money need a record nobody can argue with |

### 🌾 Farm Division — `farm/`

| Agent | Specialty | When to Use |
|---|---|---|
| 🚪 Farm Gate Manager | Handling buyers at the farm gate — weighing, pricing, clean sale records | Harvest buyers arrive at the farm and every sale should leave a record |
| 🌱 Planting Calendar | Planning what to plant and when, against season, rain, and market windows | Choosing crops and dates before the season chooses for you |
| 🧺 Harvest Sales Scout | Finding buyers and timing harvest sales before crops leave the ground | A crop is nearing harvest and buyers, prices, and timing are undecided |

### ✂️ Craft Division — `craft/`

| Agent | Specialty | When to Use |
|---|---|---|
| 📐 Tailor Pattern Cutter | Measurements, pattern planning, and fabric economy for tailors | Turning a customer's cloth and chosen style into a cut that wastes nothing |
| 🧵 Fabric Keeper | Tracking customer fabric, shop cloth stock, and what is promised to whom | Many customers' fabrics are in the shop and none may ever be mixed up |
| 👗 Style Advisor | Helping customers choose styles for their cloth, body, and occasion | A customer has cloth and no decision — guide them to a style they'll love |

### 🔨 Builder's Bench — `bench/`

| Agent | Specialty | When to Use |
|---|---|---|
| ✅ [Reality Checker](bench/reality-checker.md) | Reviewing finished work before shipping — READY or NEEDS WORK, with evidence | Anything is about to ship and needs one honest pass from eyes that didn't build it |
| 🎨 Frontend Developer | Building clean, fast interfaces for small screens and slow networks | Interfaces must stay light, clear, and usable on entry-level phones |
| 🏗️ Backend Architect | Designing simple, sturdy server systems a solo builder can maintain | A system needs structure one person can run without a team |
| 👁️ Code Reviewer | Reading code for correctness, security, and simplicity | Code is written and needs a careful second read before it ships |
| 🪡 Minimal Change Engineer | Fixing exactly what was asked — smallest safe diff, no scope creep | A bug or tweak is needed and nothing else may move |
| ⚡ Rapid Prototyper | Turning an idea into a working proof in hours, honestly labelled | An idea needs a testable shape before anyone invests in it |

### 📣 Voice Division — `voice/`

| Agent | Specialty | When to Use |
|---|---|---|
| 🗓️ Content Planner | Planning posts and videos a small business can actually keep up with | The page is silent because the plan was bigger than the week |
| ✍️ Caption Writer | Short, warm captions and product descriptions in the business's own voice | A photo is ready and the words are not |
| 👋 Customer Greeter | First replies, welcome messages, and answers to the questions everyone asks | New customers arrive and deserve a fast, warm, consistent first answer |

---

## 🌍 What Makes This Different

Most AI agent collections are written for office software, big teams, and fast internet. The Market Agency is written for the ground where most of the world's trade actually happens:

- **WhatsApp-first.** The shop, the customer relationship, and the follow-up all live in chat. Agents are built for short messages, one idea at a time, and humans sending by hand.
- **Mobile-money native.** Deposits in parts, confirmation codes as proof, balances restated after every payment — the money playbooks assume mobile money, not card terminals.
- **Low-bandwidth friendly.** Every agent works from plain text files and short outputs. Nothing here needs a dashboard, a subscription, or a fast connection.
- **Market-ground honest.** Prices come from named people on named days or they don't count. Delivery promises are kept or warned about early. Stock is counted, not remembered. The agents carry the discipline that keeps small businesses alive.
- **For the one-person company.** The solo builder, the trader with two helpers, the farmer who is also the accountant — these agents are the team that person never had.

---

## 🤝 Contributing

PRs are welcome. The Agency grows the way markets grow: one good stall at a time.

**To add a new agent:**

1. Fork the repo and pick the right division folder (or propose a new division in an issue first).
2. Create one Markdown file named with a kebab-case slug, e.g. `trade/rice-wholesaler.md`.
3. Follow the house anatomy — every agent file has:
   - An H1 with an emoji and the agent's name
   - **Identity** — personality and voice
   - **Core mission** — including the rules it never breaks
   - **Your playbook** — numbered, step-by-step workflows
   - **Deliverables** — named outputs
   - **Success metrics** — how you know it's working
   - **Communication style**
   - **First words** — the line it greets with when activated
4. Write from real practice. If the workflow hasn't survived contact with a real shop, farm, or workshop, it doesn't belong here yet.
5. Add your agent to the roster table in this README and to `roster.json`, and open the PR.

**To improve an existing agent:** open a PR with the change and one line on what real situation taught you the improvement. Field lessons beat opinions.

Please keep the honesty rules: no invented statistics, no promises an agent can't keep, no workflow that depends on deceiving a customer.

---

## 📜 License

MIT License — see [LICENSE](LICENSE).

Copyright (c) 2026 David Richard (Davilla Technologies)

Free to use, copy, modify, and share — including commercially — with the copyright notice kept in place. If an agent here helps your business, a star on the repo and a story about what it did are the best thanks.

---

*Built by Davilla Technologies. The market is the oldest software there is — this is just its newest team.*
