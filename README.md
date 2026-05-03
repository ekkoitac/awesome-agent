# Awesome Agent

> A curated map of AI agents, agent harnesses, coding agents, frameworks, workflow runtimes, observability tools, and agent ecosystem protocols.

`awesome-agent` is a compact guide for builders who want to understand the modern agent stack: products that run agents, tools that help developers code with agents, frameworks for building agents, workflow systems that orchestrate them, and the protocols that let agents connect to tools, users, editors, and each other.

Inspired by [awesome-agent-harness](https://github.com/mahonzhan/awesome-agent-harness) and [awesome-agents](https://github.com/kyrolabs/awesome-agents), this list favors active, useful, and easy-to-compare projects over raw volume.

## Contents

- [Agent Harnesses & Products](#agent-harnesses--products)
- [Coding Agents](#coding-agents)
- [Agent Frameworks](#agent-frameworks)
- [Workflow & Orchestration](#workflow--orchestration)
- [AgentOps & Observability](#agentops--observability)
- [Protocols & Standards](#protocols--standards)
- [Contributing](#contributing)
- [License](#license)

## Agent Harnesses & Products

Agent harnesses and products package model access, tools, memory, planning, automation, or execution loops into a usable agent experience.

| Project | Category | Developer / Organization | Open Source | Notes |
| --- | --- | --- | --- | --- |
| [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw) | Personal agent runtime | ZeroClaw Labs | Yes | Rust runtime for a personal AI assistant you own, with local execution, channels, tools, and provider routing. |
| [AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | Autonomous agent | Significant Gravitas | Yes | Early autonomous agent project focused on goal decomposition and tool-driven execution. |
| [BabyAGI](https://github.com/yoheinakajima/babyagi) | Task loop agent | Yohei Nakajima | Yes | Minimal task creation and prioritization loop that helped define early agent patterns. |
| [OpenHands](https://github.com/All-Hands-AI/OpenHands) | Software agent platform | All Hands AI | Yes | Agent platform for software development tasks in a sandboxed workspace. |
| [Devin](https://devin.ai) | Software engineering agent | Cognition | No | Commercial agent for planning, coding, testing, and shipping software tasks. |
| [Manus](https://manus.im) | General-purpose agent | Butterfly Effect | No | Hosted agent product for multi-step digital work across tools and workflows. |
| [Replit Agent](https://replit.com/agent) | App-building agent | Replit | No | Agentic software creation inside Replit workspaces. |
| [v0](https://v0.dev) | UI generation agent | Vercel | No | Product-focused agent for generating and iterating on web interfaces. |
| [Bolt.new](https://bolt.new) | App-building agent | StackBlitz | No | Browser-based agent workspace for creating, editing, and deploying applications. |
| [Lovable](https://lovable.dev) | App-building agent | Lovable | No | Product-building agent focused on turning prompts into full-stack applications. |
| [browser-use](https://github.com/browser-use/browser-use) | Browser agent | Browser Use | Yes | Library and product ecosystem for controlling browsers with LLM agents. |

## Coding Agents

Coding agents help developers inspect repositories, edit files, run commands, review changes, and coordinate software work.

| Project | Category | Developer / Organization | Open Source | Notes |
| --- | --- | --- | --- | --- |
| [Codex](https://github.com/openai/codex) | Terminal coding agent | OpenAI | Yes | Local coding agent that runs in the terminal and helps produce software changes. |
| [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) | Terminal coding agent | Anthropic | Limited | Agentic coding tool for working with codebases from the command line. |
| [Aider](https://github.com/Aider-AI/aider) | Terminal pair programmer | Aider AI | Yes | Git-aware pair programmer that edits code with LLMs from the terminal. |
| [Cline](https://github.com/cline/cline) | IDE coding agent | Cline | Yes | VS Code agent that can read files, edit code, run commands, and use browser tools. |
| [Roo Code](https://github.com/RooVetGit/Roo-Code) | IDE coding agent | Roo Code | Yes | VS Code agent derived from Cline with role modes and workflow customization. |
| [OpenCode](https://github.com/sst/opencode) | Terminal coding agent | SST | Yes | Terminal-native coding agent with a focus on fast project navigation and edits. |
| [Continue](https://github.com/continuedev/continue) | IDE assistant | Continue | Yes | Open-source coding assistant for autocomplete, chat, and custom workflows. |
| [Plandex](https://github.com/plandex-ai/plandex) | Coding agent | Plandex | Yes | AI coding engine for larger tasks, plans, and multi-file code changes. |
| [GPT Pilot](https://github.com/Pythagora-io/gpt-pilot) | App-building agent | Pythagora | Yes | Developer agent for building applications through iterative implementation steps. |
| [SWE-agent](https://github.com/SWE-agent/SWE-agent) | Issue-solving agent | Princeton NLP | Yes | Research-backed agent for resolving GitHub issues in software repositories. |
| [Goose](https://github.com/block/goose) | Local coding agent | Block | Yes | Open-source agent that connects models to local developer tools and workflows. |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | Terminal coding agent | Google | Yes | Command-line coding agent for working with Google Gemini models. |
| [Qwen Code](https://github.com/QwenLM/qwen-code) | Terminal coding agent | Alibaba / Qwen | Yes | Coding agent built around Qwen models and command-line workflows. |
| [Cursor](https://cursor.com) | AI code editor | Anysphere | No | AI-native editor for code completion, repository chat, and agentic edits. |
| [Windsurf](https://windsurf.com) | AI code editor | Cognition | No | Agentic coding environment for repository-wide changes and workflows. |
| [GitHub Copilot](https://github.com/features/copilot) | Coding assistant | GitHub | No | AI coding assistant integrated into editors, GitHub, and developer workflows. |

## Agent Frameworks

Agent frameworks provide the building blocks for tool calling, memory, planning, state, evaluation, and multi-agent coordination.

| Project | Category | Developer / Organization | Open Source | Notes |
| --- | --- | --- | --- | --- |
| [LangChain](https://github.com/langchain-ai/langchain) | LLM app framework | LangChain | Yes | General framework for model calls, tools, chains, retrieval, and agent workflows. |
| [LangGraph](https://github.com/langchain-ai/langgraph) | Stateful agent framework | LangChain | Yes | Graph-based framework for durable, controllable, stateful agent applications. |
| [LlamaIndex](https://github.com/run-llama/llama_index) | Data and agent framework | LlamaIndex | Yes | Connects LLMs to private data, retrieval workflows, tools, and agents. |
| [AutoGen](https://github.com/microsoft/autogen) | Multi-agent framework | Microsoft | Yes | Framework for building conversational and multi-agent applications. |
| [CrewAI](https://github.com/crewAIInc/crewAI) | Multi-agent framework | CrewAI | Yes | Role-based framework for coordinating teams of agents around tasks. |
| [Semantic Kernel](https://github.com/microsoft/semantic-kernel) | Agent SDK | Microsoft | Yes | SDK for integrating LLMs, planners, functions, memory, and agents into apps. |
| [Haystack](https://github.com/deepset-ai/haystack) | NLP and agent framework | deepset | Yes | Framework for search, retrieval, pipelines, and LLM-powered applications. |
| [DSPy](https://github.com/stanfordnlp/dspy) | Programming framework | Stanford NLP | Yes | Framework for programming and optimizing language model pipelines. |
| [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | Agent SDK | OpenAI | Yes | SDK for building agents with tools, handoffs, tracing, and guardrails. |
| [Google ADK](https://google.github.io/adk-docs/) | Agent SDK | Google | Yes | Agent Development Kit for building, evaluating, and deploying agents. |
| [PydanticAI](https://github.com/pydantic/pydantic-ai) | Python agent framework | Pydantic | Yes | Type-safe Python framework for agent and LLM application development. |
| [Vercel AI SDK](https://github.com/vercel/ai) | TypeScript AI SDK | Vercel | Yes | TypeScript toolkit for AI apps, chat interfaces, tool calls, and streaming. |
| [MetaGPT](https://github.com/geekan/MetaGPT) | Multi-agent framework | DeepWisdom | Yes | Multi-agent software company pattern for requirements, design, tasks, and code. |
| [smolagents](https://github.com/huggingface/smolagents) | Lightweight agent framework | Hugging Face | Yes | Minimal Python framework for tool-using agents with simple abstractions. |

## Workflow & Orchestration

Workflow systems are not always agent-first, but they are often the execution backbone for reliable agent products.

| Project | Category | Developer / Organization | Open Source | Notes |
| --- | --- | --- | --- | --- |
| [Temporal](https://github.com/temporalio/temporal) | Durable workflow engine | Temporal Technologies | Yes | Reliable workflow execution for long-running, retryable, stateful systems. |
| [Prefect](https://github.com/PrefectHQ/prefect) | Workflow orchestration | Prefect | Yes | Python orchestration platform for scheduled and observable workflows. |
| [Dify](https://github.com/langgenius/dify) | LLM app platform | LangGenius | Yes | Platform for building LLM apps, workflows, RAG systems, and agents. |
| [Flowise](https://github.com/FlowiseAI/Flowise) | Visual workflow builder | FlowiseAI | Yes | Low-code builder for LLM flows, agents, tools, and integrations. |
| [Langflow](https://github.com/langflow-ai/langflow) | Visual agent builder | Langflow | Yes | Visual environment for composing LangChain and LLM-powered workflows. |
| [Burr](https://github.com/DAGWorks-Inc/burr) | Stateful app framework | DAGWorks | Yes | Framework for state machines and traceable AI application workflows. |

## AgentOps & Observability

AgentOps tools help teams monitor, debug, evaluate, and improve agent behavior after prototypes become real systems.

| Project | Category | Developer / Organization | Open Source | Notes |
| --- | --- | --- | --- | --- |
| [Langfuse](https://github.com/langfuse/langfuse) | LLM observability | Langfuse | Yes | Open-source tracing, prompt management, datasets, and evaluation workflows. |
| [LangSmith](https://www.langchain.com/langsmith) | Agent observability | LangChain | No | Hosted tracing, debugging, evaluation, and experiment tracking for LLM apps. |
| [Arize Phoenix](https://github.com/Arize-ai/phoenix) | Observability and evals | Arize AI | Yes | Open-source tracing and evaluation platform for LLM applications and agents. |
| [Helicone](https://github.com/Helicone/helicone) | LLM proxy analytics | Helicone | Yes | Observability, logging, caching, rate limits, and cost tracking for model calls. |
| [Braintrust](https://www.braintrust.dev) | Evaluation platform | Braintrust | No | Evaluation-first platform for prompts, agents, experiments, and datasets. |
| [Weights & Biases Weave](https://github.com/wandb/weave) | Tracing and evals | Weights & Biases | Yes | Tooling for tracing, analyzing, and evaluating LLM-powered applications. |

## Protocols & Standards

Protocols and conventions make agent systems easier to connect, embed, inspect, and reuse across tools.

| Project | Category | Developer / Organization | Open Source | Notes |
| --- | --- | --- | --- | --- |
| [MCP](https://modelcontextprotocol.io) | Tool and context protocol | Anthropic | Yes | Model Context Protocol for connecting agents to tools, data, and external systems. |
| [A2A](https://a2a-protocol.org) | Agent-to-agent protocol | Google | Yes | Protocol for agent discovery, task delegation, and cross-agent collaboration. |
| [ACP](https://agentcommunicationprotocol.dev) | Editor-agent protocol | Zed / JetBrains | Yes | Agent Client Protocol for integrating agents with editors and IDEs. |
| [AG-UI](https://docs.ag-ui.com) | Agent-user UI protocol | AG-UI community | Yes | Event protocol for connecting agent backends with interactive frontends. |
| [llms.txt](https://llmstxt.org) | LLM-readable web convention | Answer.AI / community | Yes | Convention for exposing concise, model-readable guidance and documentation. |
| [AGENTS.md](https://agents.md) | Project instruction convention | Agentic AI Foundation | Yes | Convention for repository-level instructions used by coding agents. |

## Contributing

Contributions are welcome. Please keep additions useful, verifiable, and easy to compare.

Suggested contribution format:

```markdown
| [Project](https://example.com) | Category | Developer / Organization | Yes/No/Limited | One-line note about what makes it useful. |
```

Good contributions usually include:

- A working project or product link.
- The primary category where the project best fits.
- The developer, company, lab, or community behind it.
- Whether the core project is open source, closed source, limited, or source-available.
- A concise note focused on practical use, not marketing copy.

## License

This repository is licensed under the [MIT License](LICENSE).
