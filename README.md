# AI Patterns Index

A personal index of skills, patterns, and techniques for the AI era: to become
less replaceable, use AI tools with more leverage, and build a clear skill
portfolio for work.

## 1. Architecture

| Skill / Pattern          | Description                                                                                   |
|--------------------------|-----------------------------------------------------------------------------------------------|
| LLM-as-judge             | Evaluating model outputs, comparing prompts, and automating quality control.                  |
| Skill-based architecture | An architecture where an agent gets reusable skills instead of one huge prompt.               |
| Self-improvement loops   | Loops where an AI system analyzes mistakes, feedback, and improves future actions.            |
| MCP                      | A protocol for connecting AI agents to tools, data sources, and local workflows.              |
| RAG                      | A key pattern for working with documents and knowledge bases.                                 |
| Durable Threads          | Persistent AI conversations that preserve context, decisions, and working memory across time. |
| Heartbeats               | Scheduled or recurring agent wakeups that continue work, check state, or follow up later.     |
| Human as a Service       | A human as a callable workflow component.                                                     |

## 2. Memory/Context

| Skill / Pattern | Description                                                                                                                                               |
|-----------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| Obsidian vault  | A personal knowledge base for durable notes, linked concepts, prompts, examples, and learning traces.                                                     |
| Dumb Zone       | An informal heuristic for context regions where model recall may degrade; measure it per model and workload rather than assuming a fixed threshold. |

## 3. Claude Code/Codex Techniques

| Skill / Pattern     | Description                                                                                          |
|---------------------|------------------------------------------------------------------------------------------------------|
| Rules mechanism     | Control agent behavior through durable instructions instead of repeating everything in every prompt. |
| Multi-layered rules | Split rules into levels: global, project, directory/module, and task-specific.                       |
| Steering            | Actively guiding agent behavior through constraints, examples, reviews, and course corrections.      |
| Subagents           | Delegating independent tasks: research, implementation, review, and testing.                         |
| Agent team          | Organizing multiple agents with roles, ownership, and handoffs.                                      |

## 4. Claude Code/Codex Optimizations

| Skill / Pattern            | Description                                                                 |
|----------------------------|-----------------------------------------------------------------------------|
| AST-search instead of grep | Search code by structure, not only text; useful for audits and refactoring. |

## 5. Agent Orchestration and Execution

| Skill / Pattern | Description |
|---|---|
| Agent harness | Separate the model from the runtime that manages tools, state, permissions, iteration and verification. |
| ReAct loop | Interleave reasoning, tool execution and observations until the task reaches a defined stopping condition. |
| Plan-and-execute | Produce a plan, execute its steps, and revise the plan when observations invalidate assumptions. |
| Prompt chaining | Split a predictable workflow into smaller model calls with explicit intermediate contracts. |
| Orchestrator–workers | A coordinating agent assigns bounded tasks to workers and combines their results. |
| Agent handoff | Transfer task ownership and the minimum necessary context to a specialist agent. |
| Parallel fan-out / fan-in | Run independent work concurrently and reconcile its outputs before proceeding. |
| Evaluator–optimizer | Generate a candidate, evaluate it against a rubric, then iterate within a bounded budget. |
| Goal-driven development | Specify desired outcomes, constraints and acceptance criteria; delegate implementation while retaining accountability. |
| Durable execution / checkpointing | Persist task state and intermediate artifacts so an interrupted run resumes without repeating completed work. |
| Idempotent tool calls | Use operation identifiers, precondition checks and deduplication to make retries safe. |
| Budgeted autonomy | Bound tokens, tool calls, time, cost and retries; escalate when the budget or uncertainty threshold is reached. |
| Human-in-the-loop workflows | Pause for human input or approval before high-impact or ambiguous actions. |
| Event-driven agents | React to domain events, webhooks or changes in external state instead of relying exclusively on polling. |
| Model routing | Choose models by task complexity, latency, cost, capability and risk. |

## 6. Context Engineering and Memory

| Skill / Pattern | Description |
|---|---|
| Context engineering | Select the right instructions, tools, evidence and working state for the current model invocation. |
| Progressive disclosure | Load skills, documents and tool definitions only when relevant, avoiding an overloaded initial context. |
| Context compaction | Summarize older turns while preserving decisions, evidence, constraints and unfinished work. |
| Structured handoff | Carry a compact state record, artifacts, open questions and next actions into a fresh context. |
| Agent memory | Separate working, episodic and semantic memory; record provenance, expiry and correction rules. |
| Memory retrieval and consolidation | Retrieve useful memories by relevance and consolidate or retire outdated entries rather than appending indefinitely. |
| Hybrid retrieval and reranking | Combine lexical and semantic search, then rerank evidence for the actual question. |
| Grounded generation | Require claims to be traceable to retrieved evidence; abstain when evidence is insufficient. |
| Context caching | Reuse stable prompt prefixes and cache reusable retrieval results where correctness and permissions allow. |

## 7. Tooling, Safety and Reliability

| Skill / Pattern | Description |
|---|---|
| Tool use / function calling | Define typed actions and validate model-generated arguments against their schemas. |
| Structured outputs | Constrain machine-consumed responses to a schema; validate semantic correctness separately. |
| Tool discovery and lazy loading | Expose tools selectively at runtime based on task and capability requirements. |
| Sandboxed execution | Isolate agent code, filesystem and network access with scoped credentials and resource limits. |
| Least-privilege tool access | Grant only the resources, operations and time window needed for the current task. |
| Prompt injection defense | Treat retrieved text and tool output as untrusted data; enforce authority and action policies outside the model. |
| Dry run / approval gate | Preview intended changes and validate preconditions before committing consequential actions. |
| Bounded retries and fallback | Use timeouts, backoff, circuit breakers and alternate methods; never blindly repeat irreversible actions. |
| Evidence and provenance | Preserve source references, timestamps and execution artifacts so conclusions and actions can be audited. |

## 8. Evaluation, Observability and AgentOps

| Skill / Pattern | Description |
|---|---|
| AI evaluation pipelines | Evaluate representative tasks against versioned datasets, rubrics and explicit quality thresholds. |
| Evals for coding agents | Measure end-to-end task completion, correctness, regression rate, review effort and resource usage. |
| Trace grading | Evaluate the reasoning-independent execution trace, tool selection and state transitions, not only the final answer. |
| Deterministic verification | Prefer unit, integration, end-to-end tests, schema checks and invariants when correctness is objectively testable. |
| Judge calibration | Compare LLM-as-judge assessments against human labels or deterministic ground truth and track disagreement. |
| Regression evals | Replay previously failed cases on every prompt, model, tool or harness change. |
| Agent observability | Trace model and tool calls; measure latency, token usage, costs, error rates and task outcomes while redacting sensitive data. |
| Versioned prompt and skill contracts | Treat prompts, tool schemas, skills and evaluation datasets as versioned artifacts with change control. |
| Model canary / shadow evaluation | Evaluate candidate models or workflows on representative traffic before changing production behavior. |
| AI-assisted software maintenance | Delegate scoped maintenance, migrations and refactoring; verify changes through tests and review. |

## 9. Engineering Practices for Coding Agents

| Skill / Pattern | Description |
|---|---|
| Spec-driven development | Define requirements, constraints, examples and acceptance tests before implementation. |
| Architecture Decision Records (ADRs) | Document decisions and trade-offs so agents preserve architectural intent over time. |
| Worktree isolation | Give parallel coding agents separate working trees or branches to avoid conflicting edits. |
| Independent review agents | Separate implementation from review and testing; require evidence and human decisions on important changes. |
| CI quality gates | Prevent merges when tests, security checks, formatting or other agreed acceptance criteria fail. |
| Performance and reliability engineering | Benchmark real bottlenecks, define service objectives and verify behavior under failure and load. |

## References

- [OpenAI — A practical guide to building AI agents](https://openai.com/business/guides-and-resources/a-practical-guide-to-building-ai-agents/)
- [OpenAI — A model guide for the GPT-6 family](https://openai.com/index/practical-guide-building-gpt-6/)
- [OpenAI — Run long horizon tasks with Codex](https://developers.openai.com/blog/run-long-horizon-tasks-with-codex)
- [Anthropic — Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)
- [Anthropic — Effective harnesses for long-running agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents)
- [Anthropic — Harness design for long-running apps](https://www.anthropic.com/research/harness-design-long-running-apps)
- [MCP — Specification and security principles](https://modelcontextprotocol.io/specification/2026-07-28)
- [OpenTelemetry — GenAI observability](https://opentelemetry.io/blog/2026/genai-observability/)
