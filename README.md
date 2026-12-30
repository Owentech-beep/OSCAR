# OSCAR

An AI operating system for a small agency. OSCAR keeps leads, clients, projects, invoices and email in one place, and you can run it by talking to it in plain language.

![OSCAR dashboard design concept](.github/cover.webp)

*Design concept. The names and figures are samples.*

## What it does

- **Assistant:** ask about the business or give it work, by text or voice
- **Leads:** search, score and qualify leads, and analyse a lead's website
- **Clients, projects, tasks and calendar:** connected to each other
- **Email:** draft, schedule, send and track outreach
- **Invoices and reports:** PDF invoices, revenue and pipeline figures
- **Memory:** saves useful context and finds it again later

## Engineering notes

- **The AI asks before it acts.** Reading is free, but creating, changing, sending or deleting goes through a [confirmation step](server/services/confirmation.service.js). The rules live in one [policy file](server/services/action-policy.service.js), not in a prompt.
- **It works only through defined tools.** Each tool has a validated input and calls the same services as the screens, so the AI has no side door to the data.
- **It does not invent numbers.** Figures come from the database.
- **Everything is logged,** so you can see what was done and by whom.
- **The tools are also available over MCP,** behind their own authentication.

```mermaid
flowchart LR
  U[You] --> C[Chat or voice]
  C --> A[OSCAR agent]
  A --> T{Does the tool change anything?}
  T -- No --> S[Services]
  T -- Yes --> Q[Ask for confirmation]
  Q -- Approved --> S
  S --> D[(MongoDB)]
  S --> L[Activity log]
```

## Built with

Node.js, Express 5, EJS, MongoDB with Mongoose, OpenAI Agents SDK, Model Context Protocol, Socket.IO, Zod, Resend and PDFKit. The 3D brain uses React Three Fiber.

## Run it locally

You need Node.js 22 or newer, MongoDB and an OpenAI API key.

```bash
git clone https://github.com/Owentech-beep/OSCAR.git
cd OSCAR
npm install
cp .env.example .env    # fill in your own values
npm run create-admin
npm run dev             # http://localhost:3000
```

| Command | What it does |
|---|---|
| `npm test` | Runs the tests |
| `npm run build:install`, then `npm run build` | Builds the 3D brain |
| `npm run mcp` | Starts the MCP server |

## Where things are

| Folder | What is in it |
|---|---|
| `server/agents/` | The assistant and its specialist agents |
| `server/tools/` | What the assistant is able to do |
| `server/services/` | Business rules, confirmations and logging |
| `server/mcp/` | The MCP server |
| `client/` | The 3D brain |
| `views/`, `public/` | Screens and styles |

## Licence

Proprietary software developed for OwenTech. Copying, redistribution or commercial use needs permission from the owner.

---

Built by **[Owen Makhuwila](https://github.com/Owentech-beep)** · [Portfolio](https://owentech-official-portfolio.vercel.app/projects/oscar-ai) · [LinkedIn](https://www.linkedin.com/in/owen-makhuwila-3772a5428/)
