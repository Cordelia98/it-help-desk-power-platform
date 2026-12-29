# 🛠️ Smart IT Help Desk — Microsoft Power Platform

An end-to-end IT support solution built on **Microsoft Power Platform**: employees get instant answers from an AI chatbot, unresolved issues become tickets automatically, AI classifies every ticket, requesters are notified by email, and IT managers track everything on a Power BI dashboard.

Built with **zero Azure cost**, using only Power Platform low-code tools.

![Power BI Dashboard](screenshots/01-powerbi-dashboard.png)

---

## 📌 Business Problem

IT support teams lose time on repetitive questions ("VPN won't connect", "I forgot my password") and on manually sorting incoming tickets. Employees wait for answers to issues they could solve themselves in a few minutes.

**This solution:**
- Answers common questions instantly from an approved knowledge base (no made-up answers)
- Opens a ticket only when self-service doesn't solve the problem
- Uses AI to set each ticket's **category** and **priority**, so urgent issues surface first
- Keeps the requester informed by email at every stage
- Gives the IT manager a live view of workload and trends

## 🎯 Scope

The project deliberately covers **5 support areas**. Anything outside them is routed to the IT team as a ticket instead of being guessed.

| Area | Examples |
|---|---|
| 🔐 VPN & remote access | Connection drops, authentication errors, certificate errors |
| 🔑 Password & account | Forgotten password, locked account, MFA problems |
| 📧 Email (Outlook) | Can't send/receive, mailbox full, profile errors |
| 🖨️ Printer | Paper jams, offline printer, adding a printer |
| 💬 Teams | Camera/microphone issues, can't join meetings |

---

## 🏗️ Architecture

```mermaid
flowchart LR
    U[👤 Employee] -->|asks question| B[🤖 Copilot Studio<br/>IT Help Desk Bot]
    B -->|RAG| K[(📄 IT Support FAQ)]
    B -->|creates ticket| D[(🗄️ Dataverse<br/>Ticket table)]
    D -->|on create| F1[⚡ Flow: Confirmation Email]
    D -->|on create| F2[⚡ Flow: AI Classification]
    F2 --> P[🧠 AI Builder Prompt<br/>IT Ticket Classifier]
    P -->|category + priority| D
    D -->|status = Resolved| F3[⚡ Flow: Resolved Notification]
    F1 --> E[📧 Requester inbox]
    F3 --> E
    D --> A[📱 Model-driven App<br/>for IT staff]
    D --> PBI[📊 Power BI Dashboard<br/>for IT manager]
```

**Two personas:**
- **Employee:** talks to the chatbot and receives email updates
- **IT specialist / manager:** works tickets in the model-driven app and monitors the dashboard

---

## 🧩 Components

### 1. Dataverse — `Ticket` table
| Column | Type | Notes |
|---|---|---|
| Ticket Number | Autonumber | `TCK-1001` format |
| Title / Description | Text | Provided by the requester |
| Category | Choice | VPN, Password & Account, Email, Printer, Teams, Other |
| Priority | Choice | Low, Medium (default), High, Critical |
| Ticket Status | Choice | New (default), In Progress, Resolved, Closed |
| Requester Email | Email | Collected by the bot |
| Resolution Notes | Text | Filled by IT |
| AI Classified | Yes/No | Set to *Yes* after AI classification |

### 2. Model-driven app — *IT Help Desk*
A ticket form (Ticket Details + Resolution sections) and an **Active Tickets** view sorted by creation date.

![Active Tickets](screenshots/09-active-tickets-view.png)

### 3. Copilot Studio — *IT Help Desk Bot*
- Answers **only** from the IT Support FAQ document and cites the section it used (RAG)
- Never invents a solution; suggests a ticket for out-of-scope questions
- Never asks for passwords, MFA codes or personal data
- When the issue persists, it collects a **title, description and email address** and creates the ticket in Dataverse

| Answer from the knowledge base | Escalation to a ticket |
|---|---|
| ![Bot answer](screenshots/02-copilot-bot-answer.png) | ![Bot escalation](screenshots/03-copilot-bot-escalation.png) |

### 4. AI Builder — *IT Ticket Classifier* prompt
A prompt that reads the ticket title and description (in Turkish) and returns structured JSON:
```json
{ "category": 122090001, "priority": 122090003, "reason": "..." }
```
The prompt lists the exact choice values and priority rules, falls back to *Other* when unsure, and returns JSON only, so the output can be written straight into Dataverse.

![AI prompt](screenshots/05-ai-prompt-json.png)

### 5. Power Automate — 3 cloud flows
| Flow | Trigger | What it does |
|---|---|---|
| **Ticket – Confirmation Email** | Ticket created | Emails the requester the ticket number and details |
| **Ticket – AI Classification** | Ticket created | Runs the AI prompt and updates Category, Priority and AI Classified |
| **Ticket – Resolved Notification** | Status changes to *Resolved* | Emails the requester the resolution notes |

| AI classification flow | Confirmation email flow |
|---|---|
| ![AI flow](screenshots/06-flow-ai-classification.png) | ![Email flow](screenshots/07-flow-confirmation-email.png) |

Result — the ticket after AI classification:

![Ticket form](screenshots/08-ticket-form-ai-classified.png)

Email received by the requester:

![Confirmation email](screenshots/04-confirmation-email.png)

### 6. Power BI — IT manager dashboard
- **Power Query:** connected to Dataverse, kept only the needed columns, converted timestamps from UTC to Istanbul time (UTC+3), renamed columns
- **DAX measures:** `Total Tickets`, `Open Tickets`, `Resolved Tickets`, `Resolution Rate`
- **Calculated column:** `Week Start` to group tickets by week
- **Visuals:** KPI cards, tickets by category, tickets by priority, tickets per week, open tickets table

```dax
Open Tickets = CALCULATE(COUNTROWS(ef_ticket), NOT ef_ticket[Ticket Status] IN {"Resolved", "Closed"})
Resolution Rate = DIVIDE([Resolved Tickets], [Total Tickets])
```

---

## 💡 Design Decisions

- **Power Platform instead of Azure:** the whole solution runs on low-code tools with no cloud infrastructure cost.
- **Limited scope (5 areas):** a bot that answers a few areas reliably is more useful than one that guesses about everything.
- **Grounded answers only:** the bot answers only from the approved FAQ and shows its source.
- **AI as an assistant, not the final authority:** the `AI Classified` flag shows which tickets were classified by AI, so IT staff can review them.
- **Solution-based development:** every component lives in one unmanaged solution with a custom publisher prefix (`ef_`), passed the **Solution Checker with 0 issues**, and can be imported into another environment.

## 🐞 Challenges Solved

| Problem | Solution |
|---|---|
| Copilot Studio agent ran out of Copilot credits | Rebuilt it as a standard-orchestration agent |
| Bot used the signed-in account's email without asking | Configured the input to always be asked from the user, identified as an email |
| Bulk-importing 30 sample tickets would trigger 30 emails and 30 AI runs | Turned the flows off before the import and back on afterwards |
| Dataverse returns timestamps in UTC, shifting tickets to the previous day | Added a +3 hour transformation in Power Query |
| Ticket numbers were generated without the `TCK` prefix | Fixed the autonumber format; numbers don't change retroactively, so test records were recreated |
| Email bodies showed literal `[Ticket Number]` text | Replaced static text with dynamic content tokens |

---

## 📁 Repository Structure

```
├── README.md
├── solution/ITHelpDesk_1_0_0_3.zip      # Power Platform solution (unmanaged)
├── powerbi/IT-Help-Desk-Dashboard.pbix  # Power BI report
├── docs/IT-Destek-SSS.docx              # Knowledge base used by the bot (Turkish)
├── data/sample_tickets.csv              # 30 sample tickets for the dashboard
└── screenshots/
```

## 🚀 How to Import

1. Open [make.powerapps.com](https://make.powerapps.com) → **Solutions** → **Import solution**
2. Select `solution/ITHelpDesk_1_0_0_3.zip`
3. Create the connections (Dataverse, Office 365 Outlook) when prompted
4. Turn on the three cloud flows
5. Optionally import `data/sample_tickets.csv` into the Ticket table (turn the flows off during the import)
6. Open the `.pbix` file in Power BI Desktop and point the Dataverse source to your environment

## 🧰 Tech Stack

`Dataverse` · `Power Apps (model-driven)` · `Power Automate` · `AI Builder` · `Copilot Studio` · `Power BI` · `DAX` · `Power Query`

---

👩‍💻 **Eda Fırat** — [GitHub](https://github.com/Cordelia98)
