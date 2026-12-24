# Week 2: Becoming an AI Architect

My notes from Week 2 of the **AI FDE: The Forward Deployed Engineer & Agentic AI Architect** course.

📒 [Full course notes on Notion](https://app.notion.com/p/AI-FDE-The-Forward-Deployed-Engineer-Agentic-AI-Architect-4246f6c2098380159d4df5abaea98e16)

## Progress

| Day | Topic                               | Status      |
| --- | ----------------------------------- | ----------- |
| 1   | Architecture, Evals, Observability  | ✅ Done     |
| 2   | Agentic RAG, MCP, Memory            | ✅ Done     |
| 3   | Durable State and Human in the Loop | ⏳ Upcoming |
| 4   | Agent Teams, Swarms, Fleet          | ⏳ Upcoming |
| 5   | Self-Improvement, RSI               | ⏳ Upcoming |

## Day 1: Architecture, Evals, Observability

### Traps to avoid

1. Start with a business problem you can measure. First try solving it without agents and LLMs; they're not always needed.
2. Start with one agent and one controlled workflow. Add agents only when they improve the measured performance.
3. Measure decisions against real-world outcomes. LLMs generate plausible content, not necessarily accurate content.

### When to add another agent

Context isolation, an independent check, cost efficiency, speed, or security through focused permissions.

### Key ideas

- Business logic often belongs in code rather than prompts.
- Prioritize data science and system design over agent architecture.
- Three kinds of evals: direct measurement, LLM as a judge, human review.
- Tie evals to business outcomes, and combine model metrics with outcome metrics.

### Metrics

| Metric                | Meaning                                                                  |
| --------------------- | ------------------------------------------------------------------------ |
| Precision             | TP / (TP + FP): of those predicted positive, the share actually positive |
| Recall                | TP / (TP + FN): of the actual positives, the share predicted positive    |
| Accuracy              | Right decision and payout                                                |
| Decision accuracy     | Right decision only                                                      |
| Cohen's kappa         | Agreement after allowing for chance                                      |
| Cost of mistakes      | The cost matrix added up over all cases                                  |
| Straight-through rate | Share of cases settled without a human                                   |

### Observability with Langfuse

- **Traces:** every model and tool call, with tokens, cost and time
- **Datasets:** test cases with their expected answers
- **Experiments:** a version of the agent run over a dataset
- **Scores:** recorded for each case and each run

## Day 2: Agentic RAG, MCP, Memory

### RAG and Agentic RAG

- **RAG:** search for relevant context and add it to the prompt (chunk, embed, search).
- **Agentic RAG:** the agent decides when to search and what to search for, and can search again.
- **Retrieval evals:** precision, recall and Mean Reciprocal Rank; for agents, also the facts found, the searches made, cost and latency.

### MCP (Model Context Protocol)

- An open standard for connecting AI applications to tools and data.
- A host runs one MCP client for each server it uses.
- **stdio** for local processes, **Streamable HTTP** for servers at a URL.
- **Benefits:** large ecosystem, works in any host, OAuth, any language.
- **Downsides:** context cost, injection risks, uneven quality, sometimes unnecessary.
- If a tool is only for your own agent, there's usually no need for MCP.

### Memory

- **Short-term:** the conversation history.
- **Long-term:** saved across sessions and searched with a tool.
- **Lab:** long-term memory with Qdrant, using Agentic RAG over MCP.

## Practice project: clinic pre-approval

A project with made-up data that applies Days 1 and 2. An agent approves, denies or refers each request.

- **Lab 1:** tracing, scoring and Langfuse experiments, with and without a calculator tool
- **Lab 2:** memory over MCP with Qdrant, with and without retrieval

**Stack:** Python, LangChain, Langfuse, Qdrant, MCP, OpenRouter, Google Colab

## Days 3 to 5

_Notes will be added as I complete each day._
