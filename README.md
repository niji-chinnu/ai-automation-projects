# AI Automation Projects

![n8n](https://img.shields.io/badge/n8n-self--hosted-EA4B71?logo=n8n&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google%20Gemini-LLM-4285F4?logo=googlegemini&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Code%20nodes-F7DF1E?logo=javascript&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)

**Hands-on workflow automation and AI agent projects, built with n8n, LLMs and plain code.**

⚡ [Quick Start](#-quick-start) • 📂 [Projects](#-projects) • 🧰 [Skills by Project](#-skills-by-project) • 🗂️ [Repository Layout](#️-repository-layout) • 📜 [License](#-license)

* * *

## What is this?

A portfolio of automation projects, each one a working n8n workflow with its own README, test data and
notes on the problems hit along the way. Every project runs locally with one Docker command.

- 🧑‍💼 **Recruiters and hiring managers:** each project README starts with the business problem and what was built.
- 🛠️ **Engineers:** import the workflow JSON, add your own API keys and run it.
- 📚 **Learners:** each project lists the bugs I hit and how I fixed them.

All data in this repository is fictional test data. No API keys or webhook URLs are stored here.

* * *

## ⚡ Quick Start

You need [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed and running.

```bash
git clone https://github.com/niji-chinnu/ai-automation-projects.git
cd ai-automation-projects
docker compose up -d
```

Open **http://localhost:5678**, create a local n8n account, then follow the setup steps in the project's own README.

> Each project folder is self-contained: its workflows, test data and instructions live together.

To stop n8n: `docker compose down`. Your workflows are kept in the `n8n_data` Docker volume.

* * *

## 📂 Projects

![Loan Intake Agent workflow](projects/01-loan-intake-agent/images/workflow.png)

| # | Project | Problem it solves | Built with | Status |
|---|---|---|---|---|
| 01 | [Loan Intake Agent](projects/01-loan-intake-agent/) | Turns messy loan enquiries into structured data, alerts a loan officer when complete, drafts a follow-up email when not | n8n, Gemini, JavaScript, Slack, HTML form | ✅ Working |
| 02 | Multi-agent content pipeline | A chain of AI agents (research, analysis, writing, publishing) that produces and emails an article | n8n AI Agent nodes, tools, Gmail | 🛠️ Planned |

* * *

## 🧰 Skills by Project

| Skill | 01 Loan Intake |
|---|---|
| Webhooks and REST APIs | ✅ |
| LLM data extraction | ✅ |
| LLM-generated text with prompt guardrails | ✅ |
| JavaScript validation | ✅ |
| Conditional routing | ✅ |
| Slack notifications | ✅ |
| Error workflow and alerts | ✅ |
| Web form and CORS | ✅ |
| AI agents with tool calls | ⬜ Planned in project 02 |

* * *

## 🗂️ Repository Layout

```
ai-automation-projects/
├── README.md               ← this page
├── docker-compose.yml      ← runs n8n for every project
├── LICENSE
└── projects/
    └── 01-loan-intake-agent/
        ├── README.md       ← how it works, how to run it, what I learned
        ├── workflows/      ← n8n workflow exports (secrets removed)
        ├── form/           ← web form for testing
        ├── samples/        ← example requests
        └── images/         ← screenshots
```

* * *

## 📜 License

MIT. See [LICENSE](LICENSE).

**Built by Niji Narayanankutty** · [LinkedIn](https://linkedin.com/in/niji-n-0a9a872b)
