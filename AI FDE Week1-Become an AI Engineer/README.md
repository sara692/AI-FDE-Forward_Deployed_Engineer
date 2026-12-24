# Week 1: Becoming an AI Engineer

Notes and project from Week 1 of the **AI FDE: The Forward Deployed Engineer & Agentic AI Architect** course.

📒 [Full course notes on Notion](https://app.notion.com/p/AI-FDE-The-Forward-Deployed-Engineer-Agentic-AI-Architect-4246f6c2098380159d4df5abaea98e16)

**Contents:** [LLMs and Agents](#day-2-frontier-llms-and-agents) · [Coding Agents](#day-3-coding-agents-and-adlc) · [Open-Source and Token Cost](#day-4-open-source-local-token-cost) · [Harness Engineering](#day-5-harness-engineering) · [Project](#week-1-project-flightgo)

## Day 2: Frontier LLMs and Agents

**From GPT to ChatGPT:** autoregression, conversation training, reasoning training, context, tools and message history.

**Benchmarks**

- [Artificial Analysis](https://artificialanalysis.ai/)
- METR (Model Evaluation and Threat Research), a nonprofit that evaluates the capabilities of frontier AI models

| Term          | Meaning                                                                                                                                                         |
| ------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **LLM**       | A deep learning model built on a transformer (typically decoder-only), trained on massive data to predict the next token, and fine-tuned to follow instructions |
| **Agent**     | An LLM with tools in a loop to achieve a goal, with memory and state                                                                                            |
| **Harness**   | The runtime around the LLM that handles tool calls, context, guardrails, retries and policies                                                                   |
| **Framework** | A library such as LangChain or CrewAI with building blocks for agents: the agent loop, tool calling, MCP and structured output                                  |

> For a fixed workflow, building an agent instead of just using an LLM could cost more money and time.

## Day 3: Coding Agents and ADLC

**The coding agent landscape:** CLI, IDE and plugin.

**Be the boss of the project**

1. Give it a brief: the spec, the style and the success criteria, concisely, in Markdown
2. Start simple and build in phases, with success criteria for each
3. Challenge it and ask for evidence
4. You own what ships

**Working habits**

- **`AGENTS.md`:** instructions the agent reads at the start of every session. Keep it short and reference other files.
- **Permission modes:** Manual, Plan, Auto, Accept edits, Bypass permissions
- **Checkpoints:** commit often, and use `/rewind` or git to revert
- **Keep notes:** a progress file in the repo for the next session

**MCP (Model Context Protocol):** an open standard for connecting AI applications to external systems.

**ADLC:** building software with agents while staying accountable for the results.

**The UnderCover repo (course example)**

- Brief: `AGENTS.md` and docs
- Product: backend, agent, dashboard and end-to-end tests
- Data and labs
- Packages and checks

**Every change has to pass:** formatting and linting, type checking, unit tests, end-to-end tests and the pre-commit hook.

## Day 4: Open-Source, Local, Token Cost

### Basics

- **Inference:** using a trained model. It predicts the output one token at a time, feeding each token back in.
- **GPU:** a graphics card built to run huge numbers of matrix calculations in parallel
- **GPU memory:** the memory the GPU works from
- **Bandwidth:** how many GB a second the GPU can read from its memory

### Kinds of models

- **Proprietary:** only the lab has the weights, and you call the model through an API (GPT-6, Claude, Gemini)
- **Open-weight:** the weights are free to use; training data and methods are private
- **Dense:** every weight works on every token
- **Mixture of Experts:** a router picks a few specialized sub-networks
- **Distillation:** a smaller model made from a flagship model, typically far less capable

### Quantization

Storing each weight in fewer bits shrinks the model and speeds it up. **Quantization-aware training** simulates 4-bit rounding during training, so it loses less than rounding afterwards.

| Precision | Bits | Where you see it   |
| --------- | ---- | ------------------ |
| BF16      | 16   | What labs publish  |
| FP8       | 8    | Most providers     |
| Q8_0      | 8.5  | Near-lossless GGUF |
| Q4_K_M    | 4.9  | Ollama's default   |
| NVFP4     | 4.5  | NVIDIA 4-bit float |
| MXFP4     | 4.25 | gpt-oss, Kimi K3   |

### File formats

| Format                                                    | From         | Used by                               |
| --------------------------------------------------------- | ------------ | ------------------------------------- |
| safetensors                                               | Hugging Face | vLLM, SGLang, Transformers            |
| GGUF (one file with weights, tokenizer and chat template) | llama.cpp    | llama.cpp, Ollama, LM Studio          |
| MLX                                                       | Apple        | mlx-lm, LM Studio and Ollama on a Mac |

### Tools to run models

- **Ollama:** open-source command line and desktop app
- **LM Studio:** free, closed-source desktop app
- **llama.cpp:** the original C/C++ engine inside both apps
- **vLLM:** the standard for serving many users
- **SGLang:** vLLM's main rival at scale
- **lmfit:** ranks models by how well they run on your machine

### Cost tips

- OpenRouter can send the same model to many providers, so it's better to select one.
- A prompt that gives accurate answers usually matters more than saving input tokens.
- Focus on the cost of delivering your business task.

## Day 5: Harness Engineering

| Discipline          | What you construct                     |
| ------------------- | -------------------------------------- |
| Prompt engineering  | The message to the LLM                 |
| Context engineering | The input to the agent                 |
| Harness engineering | The scaffolding for one or more agents |

**Context includes:** system prompt, long-term memory, history (short-term memory), retrieved information (RAG), available tools, user prompt and structured output.

**Harness engineering includes**

- **Context:** prompts, tools, memory
- **Workflow:** the loop the agent runs
- **State:** carried between steps
- **Sub-agents:** delegation and teams
- **Permissions:** sandboxes and approvals
- **Observability:** traces and evaluations
- **Self-improvement:** including recursive self-improvement

## Week 1 project: FlightGO

✈️ [**FlightGO: flight search and booking platform**](https://github.com/sara692/AI-FDE-Forward_Deployed_Engineer/tree/main/AI%20FDE%20Week1-Become%20an%20AI%20Engineer/FlightGO-Searching-and-Booking-Platform)

A bilingual (English and Arabic) website for searching flights and making **virtual** bookings. It is a demonstration, and no booking is sent to an airline.

| Part        | What it does                                                    |
| ----------- | --------------------------------------------------------------- |
| Public site | Search, sign-in, booking and booking history                    |
| Admin site  | Metrics, users and roles, bookings, announcements and audit log |
| Agent       | A LangChain tool-calling assistant over the same backend API    |

**Stack:** React, TypeScript, FastAPI, SQLite, LangChain, OpenRouter, SerpAPI, Playwright, Locust, Prometheus and Grafana

### How Week 1 concepts show up

| Concept                   | In FlightGO                                                     |
| ------------------------- | --------------------------------------------------------------- |
| Coding agents             | Built with opencode                                             |
| Brief and `AGENTS.md`     | Requirements written first in `docs/`                           |
| Model choice and cost     | Qwen3 Coder, then a Sonnet 5.5 review, then DeepSeek V4.1 Flash |
| Quality gates             | Linting, type checks, unit tests and end-to-end tests           |
| Harness and observability | Rate limiting, token hashing and monitoring                     |

### Lessons learned

- Write the requirements first, so the model's work can be checked.
- Automate the checks, because models can skip phases and still report success.
- Use a strong model for review only, with small, scoped input.
- Be honest about the agent: here it adds no capability beyond the search form.

### Limits

Suitable as a demonstration only. Some security items, such as HTTPS and token storage in the browser, are still open.
