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
| Dumb Zone       | The middle-to-lower section (typically beyond 40%) of a large context window where an AI model's performance, recall, and reasoning degrade significantly |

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

## 5. Next Topics For The Index

| Topic                            | Why Add It                                                                        |
|----------------------------------|-----------------------------------------------------------------------------------|
| AI evaluation pipelines          | Makes AI work measurable instead of subjective.                                   |
| Context engineering              | One of the main practical skills for working with agents.                         |
| Prompt injection defense         | Important for the security of AI products and agentic workflows.                  |
| Tool use / function calling      | A foundation for practical AI systems that take actions.                          |
| Agent memory                     | Helps build systems that learn from history and preferences.                      |
| Evals for coding agents          | Checks whether AI coding workflows are actually getting better.                   |
| Model routing                    | Optimizes quality, cost, and speed by choosing the right model.                   |
| Human-in-the-loop workflows      | Designs processes where humans remain responsible for quality and accountability. |
| AI-assisted software maintenance | A practical job-ready skill: support, migrations, refactoring, and tests.         |
