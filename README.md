# AI FDE: The Forward Deployed Engineer & Agentic AI Architect
🎓 [Course on Udemy](https://www.udemy.com/course/ai-fde-forward-deployed-engineer-agentic-ai-architect)

My notes and practice labs from a 3-week course on building, evaluating and deploying AI agents.

📒 [course notes on Notion](https://app.notion.com/p/AI-FDE-The-Forward-Deployed-Engineer-Agentic-AI-Architect-4246f6c2098380159d4df5abaea98e16)

## Roadmap

### Week 1: Become an AI Engineer ✅

| Day | Topic                          |
| --- | ------------------------------ |
| 1   | Path to FDE                    |
| 2   | Frontier LLMs and Agents       |
| 3   | Coding Agents and ADLC         |
| 4   | Open-Source, Local, Token Cost |
| 5   | Harness Engineering            |

### Week 1 project: FlightGO ✈️

[**FlightGO: flight search and booking platform**](https://github.com/sara692/AI-FDE-Forward_Deployed_Engineer/tree/main/AI%20FDE%20Week1-Become%20an%20AI%20Engineer/FlightGO-Searching-and-Booking-Platform) is a bilingual (English and Arabic) website for searching flights and making **virtual** bookings. It is a demonstration, and no booking is sent to an airline.

| Part        | What it does                                                      |
| ----------- | ----------------------------------------------------------------- |
| Public site | Search, sign-in, booking and booking history                      |
| Admin site  | Metrics, users and roles, bookings, announcements and audit log   |
| Agent       | A LangChain tool-calling assistant that uses the same backend API |

**Stack:** React, TypeScript, FastAPI, SQLite, LangChain, OpenRouter, SerpAPI (Google Flights), Playwright, Locust, Prometheus and Grafana

**How it was built, with AI coding agents**

- Wrote the requirements first, in `AGENTS.md` and `docs/`
- Built with opencode and OpenRouter, comparing models on cost and quality
- Checked the work with automated quality gates: linting, type checks, unit tests and end-to-end tests
- Reviewed it, load tested it, then hardened it with hashed session tokens, rate limiting and monitoring

**Main lesson:** written requirements and automated checks mattered more than the choice of model.

**Limits:** it is suitable as a demonstration only. Some security items, such as HTTPS and token storage in the browser, are still open. The [project README](https://github.com/sara692/FlightGO-Searching-and-Booking-Platform#readme) lists them.

### Week 2: Become an AI Architect 🔄

| Day | Topic                               | Status      |
| --- | ----------------------------------- | ----------- |
| 1   | Architecture, Evals, Observability  | ✅ Done     |
| 2   | Agentic RAG, MCP, Memory            | ✅ Done     |
| 3   | Durable State and Human in the Loop | ⏳ Upcoming |
| 4   | Agent Teams, Swarms, Fleet          | ⏳ Upcoming |
| 5   | Self-Improvement, RSI               | ⏳ Upcoming |

## What I've practiced in week 2 so far

- Building agents with LangChain
- Measuring agents with confusion matrices, precision, recall, kappa and cost of mistakes
- Tracing and running experiments with Langfuse
- Moving business logic from prompts into Python tools
- Long-term memory with Qdrant, using Agentic RAG over MCP

[**Practice project: clinic pre-approval**](https://github.com/sara692/AI-FDE-Forward_Deployed_Engineer/blob/main/AI%20FDE%20Week2-Become%20an%20AI%20Architect/Week2Day1-2-clinic_lab_practice.ipynb)

A project with made-up data: an agent approves, denies or refers requests for medical treatment. It applies the Week 2 concepts in Google Colab.

### Week 3: Become an AI FDE ⏳

| Day | Topic                                     |
| --- | ----------------------------------------- |
| 1   | AI Solutions Architect                    |
| 2   | Security, Guardrails, API Gateways        |
| 3   | Enterprise Context Layer and Integrations |
| 4   | Production Deployment                     |
| 5   | Capstone                                  |

## Tools

Python, LangChain, Langfuse, Qdrant, MCP, OpenRouter, Jupyter and Google Colab

## Setup

The labs need these keys, as Colab secrets or in a local `.env` file:

```
OPENROUTER_API_KEY=
LANGFUSE_SECRET_KEY=
LANGFUSE_PUBLIC_KEY=
LANGFUSE_BASE_URL=
```

Never commit your keys. Add `.env` to `.gitignore`.

# 👨‍💻 Implementer
**Sara Ibrahim**  
*AI | Machine Learning Engineer*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=flat&logo=linkedin)](https://www.linkedin.com/in/sara-ibrahim-omran)  
[![Email](https://img.shields.io/badge/Email-Contact%20Me-red?style=flat&logo=gmail)](mailto:Saraomran433@gmail.com)

---

## 🌟 **Let's Connect!**
I'm passionate about solving real-world problems with data and machine learning. Feel free to reach out for:
- 💼 Job opportunities and collaborations
- 📚 Technical discussions and knowledge sharing
- 🚀 Project ideas and innovative solutions

**⭐ If you find any project interesting or helpful, please give it a star!**

