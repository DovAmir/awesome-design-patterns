# Awesome Agentic Software and Architectural Design Patterns

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](contributing.md) [![Gitter](https://badges.gitter.im/repo.svg)](https://app.gitter.im/#/room/#awesome-design-patterns_Lobby:gitter.im)

> A curated list of design pattern resources for software, architecture and agentic engineering.

A [software design pattern](https://en.wikipedia.org/wiki/Software_design_pattern) is a general, reusable solution to a commonly occurring problem within a given context. This list collects catalogs of such patterns, from classic object-oriented design to building and working with AI agents. Every resource describes several patterns, not one.

**How to read an entry**

- ⭐ marks a good place to start in each section.
- The first tag is the type: `catalog`, `guide`, `paper`, `case study`, `book`, `spec` or `tool`.
- The second tag is the year published. `living` means the resource is updated continuously.

## Contents

**Agentic engineering**

- [Agent Design Patterns](#agent-design-patterns)
- [Multi-Agent Orchestration](#multi-agent-orchestration)
- [Agent Protocols & Tool Design](#agent-protocols--tool-design)
- [Context Engineering & Memory](#context-engineering--memory)
- [Coding with Agents](#coding-with-agents)
- [Software Factories & Harness Engineering](#software-factories--harness-engineering)
- [Evals & Reliability](#evals--reliability)
- [LLM Application Patterns](#llm-application-patterns)
- [Agent Security](#agent-security)

**Software and architecture**

- [Programming Language Patterns](#programming-language-patterns)
- [General Architecture](#general-architecture)
- [Cloud & Serverless](#cloud--serverless)
- [Microservices & Distributed Systems](#microservices--distributed-systems)
- [Data & Analytics](#data--analytics)
- [Databases](#databases)
- [DevOps, Containers & Platform](#devops-containers--platform)
- [Security](#security)

**More**

- [Books](#books)

## Agent Design Patterns

*Building a single agent: loops, planning, reflection, tool use, and when a plain workflow is enough.*

- ⭐ [Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents) - Anthropic's guide to composable workflow and agent patterns, with advice on when not to use agents. `guide` `2024`
- [A Practical Guide to Building Agents](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf) - OpenAI's guide to agent foundations, orchestration patterns and guardrail types. `guide` `2025`
- [Agentic AI Patterns and Workflows on AWS](https://docs.aws.amazon.com/prescriptive-guidance/latest/agentic-ai-patterns/introduction.html) - Catalog of agent patterns and LLM workflows, mapped onto classic event-driven patterns. `catalog` `living`
- [Agent Design Pattern Catalogue](https://arxiv.org/abs/2405.10467) - Academic catalogue of 18 architectural patterns for foundation-model agents, with forces, trade-offs and a decision model. `paper` `2024`
- [Awesome Agentic Patterns](https://github.com/nibzard/awesome-agentic-patterns) - Open catalog of about 200 production agent patterns, each with problem, solution, trade-offs and references. `catalog` `living`
- [Agentic Design Patterns](https://www.deeplearning.ai/the-batch/how-agents-can-improve-llm-performance/) - Andrew Ng's series on reflection, tool use, planning and multi-agent collaboration. `guide` `2024`
- [Agents](https://huyenchip.com/2025/01/07/agents.html) - Chip Huyen's chapter on tools, planning, reflection and agent failure modes. `guide` `2025`
- [12-Factor Agents](https://github.com/humanlayer/12-factor-agents) - Twelve engineering principles for production-grade LLM agents. `guide` `2025`

## Multi-Agent Orchestration

*Coordinating several agents: orchestrator and workers, supervisors, handoffs, swarms and parallel fan-out.*

- [Multi-Agent Coordination Patterns](https://claude.com/blog/multi-agent-coordination-patterns) - Anthropic's five coordination patterns, each with where it works, where it struggles and how to move between them. `catalog` `2026`
- ⭐ [Choose a Design Pattern for Your Agentic AI System](https://docs.cloud.google.com/architecture/choose-design-pattern-agentic-ai-system) - Google Cloud decision guide comparing single-agent and multi-agent patterns. `guide` `living`
- [Multi-Agent Patterns](https://docs.langchain.com/oss/python/langchain/multi-agent) - LangChain comparison of subagent, handoff, skill and router architectures, with performance trade-offs. `guide` `living`
- [Multi-Agent Workflow Patterns](https://adk.dev/workflows/patterns/) - Google Agent Development Kit catalog of multi-agent patterns with code. `catalog` `living`
- [Four Design Patterns for Event-Driven, Multi-Agent Systems](https://www.confluent.io/blog/event-driven-multi-agent-systems/) - Orchestrator-worker, hierarchical, blackboard and market-based patterns mapped onto event streaming. `guide` `2025`
- [Multi-Agents: What's Actually Working](https://cognition.com/blog/multi-agents-working) - Cognition's account of which multi-agent setups hold up in production and which do not. `guide` `2026`
- [Multi-Agent Collaboration Mechanisms: A Survey of LLMs](https://arxiv.org/abs/2501.06322) - Survey classifying multi-agent collaboration by type, structure, strategy and coordination protocol. `paper` `2025`

## Agent Protocols & Tool Design

*How agents connect to tools and to each other, and how to design what they call.*

- [Writing Effective Tools for Agents](https://www.anthropic.com/engineering/writing-tools-for-agents) - Anthropic's principles for designing, evaluating and refining tools that agents call. `guide` `2025`
- ⭐ [MCP Architecture Overview](https://modelcontextprotocol.io/docs/learn/architecture) - Official explanation of the Model Context Protocol's host, client and server model, primitives and message patterns. `spec` `living`
- [MCP Client Best Practices](https://modelcontextprotocol.io/docs/develop/clients/client-best-practices) - Official patterns for progressive tool discovery and programmatic tool calling across many servers. `guide` `living`
- [Block's Playbook for Designing MCP Servers](https://engineering.block.xyz/blog/blocks-playbook-for-designing-mcp-servers) - Design practices from building more than 60 MCP servers at Block. `guide` `2025`
- [A2A Protocol Documentation](https://a2a-protocol.org/latest/topics/key-concepts/) - Core concepts and interaction mechanisms of the Agent2Agent protocol. `spec` `living`
- [Best Practices for Skill Creators](https://agentskills.io/skill-creation/best-practices) - Authoring patterns for Agent Skills, including progressive disclosure, gotchas sections and validation loops. `guide` `living`
- [Developer's Guide to AI Agent Protocols](https://developers.googleblog.com/en/developers-guide-to-ai-agent-protocols/) - Walkthrough of six agent protocols and the problem each one solves. `guide` `2026`
- [A Survey of AI Agent Protocols](https://arxiv.org/abs/2504.16736) - Academic survey classifying agent protocols and comparing them on security, scalability and latency. `paper` `2025`

## Context Engineering & Memory

*Deciding what enters an agent's context window and what it remembers.*

- ⭐ [Effective Context Engineering for AI Agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) - Anthropic's guide to just-in-time retrieval, compaction, note-taking and sub-agent isolation. `guide` `2025`
- [Context Engineering for Agents](https://www.langchain.com/blog/context-engineering-for-agents) - Context strategies organized as write, select, compress and isolate. `guide` `2025`
- [How to Fix Your Context](https://www.dbreunig.com/2025/06/26/how-to-fix-your-context.html) - Six tactics for mitigating four named context failure modes. `guide` `2025`
- [Context Engineering for AI Agents: Lessons from Building Manus](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus) - Six production lessons on shaping context for a long-running agent. `case study` `2025`
- [Context Engineering: Memory, Compaction, and Tool Clearing](https://platform.claude.com/cookbook/tool-use-context-engineering-context-engineering-tools) - Anthropic cookbook that implements and measures three context primitives on one long-running agent. `guide` `2026`
- [LangGraph Memory Overview](https://docs.langchain.com/oss/python/concepts/memory) - Concept guide to short-term and long-term agent memory and how to write it. `guide` `living`
- [Memory in the Age of AI Agents](https://arxiv.org/abs/2512.13564) - Survey organizing agent memory by forms, functions and dynamics. `paper` `2025`

**Prompt patterns**

- [The Prompt Report](https://arxiv.org/abs/2406.06608) - Systematic survey with a taxonomy of 58 text prompting techniques. `paper` `2024`
- [Prompt Engineering Guide](https://www.promptingguide.ai/) - Open guide to prompting techniques, from few-shot to ReAct. `guide` `living`
- [Claude Prompting Best Practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) - Anthropic's reference of prompting techniques for current models, including long-horizon agentic prompting. `guide` `living`

## Coding with Agents

*A developer or team steering a coding agent in a session: planning, instruction files, skills, subagents, test-first loops and review.*

- ⭐ [Agentic Engineering Patterns](https://simonwillison.net/guides/agentic-engineering-patterns/) - Simon Willison's living guide to patterns and anti-patterns for working with coding agents. `catalog` `living`
- [Augmented Coding Patterns](https://lexler.github.io/augmented-coding-patterns/) - Lada Kesseler and Ivett Ördög's catalog of patterns, anti-patterns and obstacles for AI-augmented development. `catalog` `living`
- [AI Development Patterns](https://github.com/PaulDuvall/ai-development-patterns) - Paul Duvall's catalog of 29 patterns for building software with AI, each with maturity level, anti-patterns and examples. `catalog` `living`
- [Best Practices for Claude Code](https://code.claude.com/docs/en/best-practices) - Anthropic's guide to context, verification and enforcement practices. `guide` `living`
- [Codex Best Practices](https://learn.chatgpt.com/guides/best-practices) - OpenAI's guide to prompting, planning, AGENTS.md, skills, review and common mistakes. `guide` `living`
- [Context Engineering for Coding Agents](https://martinfowler.com/articles/exploring-gen-ai/context-engineering-coding-agents.html) - Taxonomy of rules files, skills, subagents, MCP and hooks, and who decides when each loads. `guide` `2026`
- [Advanced Context Engineering for Coding Agents](https://github.com/humanlayer/advanced-context-engineering-for-coding-agents/blob/main/ace-fca.md) - The research, plan, implement workflow and compaction techniques for large codebases. `guide` `2025`
- [Understanding Spec-Driven Development: Kiro, spec-kit, and Tessl](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html) - Taxonomy of spec-first, spec-anchored and spec-as-source development, with a critical comparison of three tools. `guide` `2025`
- [Superpowers](https://github.com/obra/superpowers) - Skills library encoding a development methodology from brainstorming through plans, test-driven development, debugging and review. `tool` `living`
- [Thoughtworks Technology Radar: Techniques](https://www.thoughtworks.com/radar/techniques) - Twice-yearly assessment of engineering techniques, including coding-agent practices to adopt, trial or treat with caution. `guide` `living`

## Software Factories & Harness Engineering

*Systems that run coding agents without a human in the session: harnesses, sandboxes, verification gates, background agents and fleets.*

- [Harness Engineering: Leveraging Codex in an Agent-First World](https://openai.com/index/harness-engineering/) - OpenAI's techniques for making a repository agent-legible and building a product with no hand-written code. `guide` `2026`
- ⭐ [Harness Engineering for Coding Agent Users](https://martinfowler.com/articles/harness-engineering.html) - Framework of guides and sensors for the outer harness that keeps coding agents on track. `guide` `2026`
- [Harness Design for Long-Running Application Development](https://www.anthropic.com/engineering/harness-design-long-running-apps) - Anthropic's planner, generator and evaluator harness for multi-hour autonomous builds. `guide` `2026`
- [StrongDM Software Factory](https://factory.strongdm.ai/) - Principles and named techniques for non-interactive development driven by specs and scenarios. `catalog` `2026`
- [Why Software Factories Fail](https://github.com/humanlayer/advanced-context-engineering-for-coding-agents/blob/main/wsff.md) - Failure modes of lights-off factories and a front-loaded review process to replace them. `guide` `2026`
- [GitHub Agentic Workflows: Design Patterns](https://github.github.com/gh-aw/patterns/chat-ops/) - Sixteen named patterns for running coding agents inside GitHub Actions. `catalog` `living`
**Case studies**

- [Minions: Stripe's One-Shot, End-to-End Coding Agents](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents) - Two-part series on how Stripe runs unattended agents with isolated devboxes, blueprints and capped CI feedback. `case study` `2026`
- [Spotify's Background Coding Agent](https://engineering.atspotify.com/2025/11/spotifys-background-coding-agent-part-1) - Four-part series on fleet-wide migrations with context engineering, verifier loops, pre-PR gates and an LLM judge. `case study` `2025`
- [What We've Learned Building Cloud Agents](https://cursor.com/blog/cloud-agent-lessons) - Cursor's lessons from a year of running background agents, including what failed. `case study` `2026`
- [Running a Software Factory Efficiently at Uber Scale](https://www.uber.com/us/en/blog/efficient-software-factory/) - Uber's techniques for controlling agent-fleet cost, from per-agent model selection to spend tiers. `case study` `2026`

## Evals & Reliability

*Testing and operating LLM applications and agents: eval design, judges, failure modes and tracing.*

- [Demystifying Evals for AI Agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) - Anthropic's guide to grader types, capability and regression evals, and strategies per agent type. `guide` `2026`
- ⭐ [AI Evals FAQ](https://hamel.dev/blog/posts/evals-faq/) - Hamel Husain and Shreya Shankar on error analysis, judge validation, synthetic data and evaluating agentic workflows. `guide` `2025`
- [Evaluation Best Practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices) - OpenAI's guide to eval design across single-turn, workflow and multi-agent architectures, with named anti-patterns. `guide` `living`
- [Evaluating the Effectiveness of LLM-Evaluators](https://eugeneyan.com/writing/llm-evaluators/) - Survey of LLM-as-judge techniques, biases and alignment metrics. `guide` `2024`
- [Establishing Best Practices for Building Rigorous Agentic Benchmarks](https://arxiv.org/abs/2507.02825) - Checklist of validity pitfalls drawn from flaws in widely used agent benchmarks. `paper` `2025`
- [Why Do Multi-Agent LLM Systems Fail?](https://arxiv.org/abs/2503.13657) - Taxonomy of 14 multi-agent failure modes drawn from annotated traces. `paper` `2025`
- [OpenTelemetry GenAI Semantic Conventions](https://github.com/open-telemetry/semantic-conventions-genai) - Vendor-neutral conventions for tracing model calls, agent invocations, tool executions and MCP. `spec` `living`
- [AgentOps: Enabling Observability of LLM Agents](https://arxiv.org/abs/2411.05285) - Taxonomy of the artifacts and data to trace across the agent lifecycle. `paper` `2024`

## LLM Application Patterns

*LLM-powered applications in general: retrieval, routing, caching, guardrails and the fine-tuning decision.*

- [Patterns for Building LLM-based Systems & Products](https://eugeneyan.com/writing/llm-patterns/) - Seven patterns: evals, RAG, fine-tuning, caching, guardrails, defensive UX and user feedback. `catalog` `2023`
- ⭐ [Emerging Patterns in Building GenAI Products](https://martinfowler.com/articles/gen-ai-patterns/) - Pattern-format write-ups of evals, embeddings, RAG, hybrid retrieval, reranking, guardrails and fine-tuning. `catalog` `2025`
- [Generative AI Design Patterns](https://github.com/lakshmanok/generative-ai-design-patterns) - Code and pattern list for the O'Reilly book cataloguing 32 patterns for generative AI applications. `book` `2025`
- [Building a Generative AI Platform](https://huyenchip.com/2024/07/25/genai-platform.html) - Reference architecture adding context construction, guardrails, routing, gateways, caching and observability step by step. `guide` `2024`
- [What We've Learned From a Year of Building with LLMs](https://applied-llms.org/) - Six practitioners' tactical, operational and strategic lessons. `guide` `2024`

**Retrieval-augmented generation**

- [RAG Techniques](https://github.com/NirDiamant/RAG_Techniques) - Runnable notebooks for more than 40 RAG techniques, from basic retrieval to Graph RAG and Corrective RAG. `catalog` `living`
- [GraphRAG Pattern Catalog](https://graphrag.com/reference/) - Neo4j's catalog of graph retriever and knowledge graph model patterns, each with context, usage and variants. `catalog` `2025`
- [Agentic Retrieval-Augmented Generation: A Survey](https://arxiv.org/abs/2501.09136) - Survey of retrieval architectures driven by agents. `paper` `2025`

**Machine learning**

- [Machine Learning Design Patterns](https://github.com/GoogleCloudPlatform/ml-design-patterns) - Code for the O'Reilly book of 30 patterns across data representation, training, serving and reproducibility. `book` `2020`
- [Distributed ML Patterns](https://github.com/terrytangyuan/distributed-ml-patterns) - Distributed machine learning system patterns. `catalog` `living`

## Agent Security

*Securing agents against prompt injection and misuse: design patterns, sandboxing, identity and risk lists.*

- ⭐ [Design Patterns for Securing LLM Agents against Prompt Injections](https://arxiv.org/abs/2506.08837) - Six design patterns that give agents resistance to prompt injection, with ten case studies. `paper` `2025`
- [AI Agent Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/AI_Agent_Security_Cheat_Sheet.html) - OWASP controls for tool least privilege, memory isolation, human approval and output validation. `guide` `living`
- [Practical Security Guidance for Sandboxing Agentic Workflows](https://developer.nvidia.com/blog/practical-security-guidance-for-sandboxing-agentic-workflows-and-managing-execution-risk/) - NVIDIA AI Red Team's mandatory and recommended sandboxing controls for coding agents. `guide` `2026`
- [How We Contain Claude Across Products](https://www.anthropic.com/research/how-we-contain-claude) - Anthropic's three containment patterns, with the failures each one missed. `guide` `2026`
- [CoSAI Secure Design Patterns for Agentic Systems](https://github.com/cosai-oasis/ws4-secure-design-agentic-systems) - Cross-industry whitepapers and runbooks on MCP security, agent identity, tool design and runtime isolation. `guide` `2026`
- [Design Tenets for Agent Identity Management Systems](https://www.nist.gov/blogs/cybersecurity-insights/design-tenets-agent-identity-management-systems) - Ten NIST tenets covering agent identity, delegation and zero standing privilege. `guide` `2026`
- [MCP Security Best Practices](https://modelcontextprotocol.io/docs/tutorials/security/security_best_practices) - Official catalog of MCP attack patterns and mitigations. `guide` `living`
- [OWASP Top 10 for Agentic Applications](https://genai.owasp.org/top-10-for-agentic-applications-2026/) - The ten most critical risks for autonomous agents, with mitigation guidance. `catalog` `2025`
- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/top-10-for-llm-applications-2026/) - The standard risk and mitigation list for LLM applications. `catalog` `2026`
- [Careful Adoption of Agentic AI Services](https://www.cisa.gov/resources-tools/resources/careful-adoption-agentic-ai-services) - Joint guidance from six national cyber agencies on designing, deploying and operating agentic systems. `guide` `2026`

## Programming Language Patterns

*One strong pattern resource per language.*

- ⭐ **Any language** - [Refactoring.Guru](https://refactoring.guru/design-patterns/catalog) - Illustrated catalog of the classic creational, structural and behavioral patterns with code in ten languages. `catalog` `living`
- **C#** - [Design Patterns Library](https://github.com/nemanjarogic/DesignPatternsLibrary) - Classic and other patterns implemented in C# with real-world examples. `catalog` `living`
- **C++** - [More C++ Idioms](https://en.wikibooks.org/wiki/More_C%2B%2B_Idioms) - Wikibooks catalog of modern C++ idioms such as RAII, CRTP and pimpl. `catalog` `living`
- **Go** - [go-patterns](https://github.com/tmrts/go-patterns) - Curated collection of idiomatic Go design and application patterns. `catalog` `living`
- **Java** - [Java Design Patterns](https://java-design-patterns.com/patterns/) - Large, actively maintained catalog of design patterns implemented in Java. `catalog` `living`
- **JavaScript** - [Learning JavaScript Design Patterns](https://patterns.addy.ie/) - Addy Osmani's book on classic and modern JavaScript patterns. `book` `living`
- **Kotlin** - [Design Patterns in Kotlin](https://github.com/dbacinski/Design-Patterns-In-Kotlin) - Classic design patterns implemented in Kotlin. `catalog` `living`
- **Python** - [Python Design Patterns](https://python-patterns.guide/) - Brandon Rhodes' guide to which classic patterns fit Python and which the language makes unnecessary. `guide` `living`
- **Rust** - [Rust Design Patterns](https://rust-unofficial.github.io/patterns/) - Community book of Rust idioms, design patterns and anti-patterns. `book` `living`
- **Swift** - [Design Patterns in Swift](https://github.com/ochococo/Design-Patterns-In-Swift) - Classic design patterns implemented in Swift. `catalog` `living`

## General Architecture

- ⭐ [System Design Primer](https://github.com/donnemartin/system-design-primer) - Guide to designing large-scale systems, covering caching, replication, partitioning, queues and their trade-offs. `guide` `living`
- [Software Architecture Guide](https://martinfowler.com/architecture/) - Martin Fowler's hub for application and enterprise architecture articles and pattern catalogs. `guide` `living`
- [Patterns of Enterprise Application Architecture](https://martinfowler.com/eaaCatalog/) - Martin Fowler's catalog of enterprise application patterns for domain logic, data sources, object-relational mapping and session state. `catalog` `2002`
- [Software Architecture Monday](https://developertoarchitect.com/lessons/) - Mark Richards' free series of more than 220 short lessons on architecture styles, patterns, anti-patterns and trade-offs. `guide` `living`
- [Patterns of Legacy Displacement](https://martinfowler.com/articles/patterns-legacy-displacement/) - Thoughtworks catalog of patterns for incrementally replacing legacy systems, such as Event Interception and Transitional Architecture. `catalog` `2024`
- [Domain-Driven Design Reference](https://www.domainlanguage.com/ddd/reference/) - Eric Evans' free summary of every pattern and definition in domain-driven design, from bounded contexts to aggregates. `catalog` `2015`
- [EDA Visuals](https://eda-visuals.boyney.io/) - David Boyne's collection of one-page visuals on event-driven architecture patterns, event design and messaging pitfalls. `catalog` `living`
- [C4 Model](https://c4model.com/) - Simon Brown's set of hierarchical abstractions and diagram types for describing software architecture. `guide` `living`
- [Architectural Decision Records](https://adr.github.io/) - Community hub of decision record templates, decision-making practices and tooling. `guide` `living`
- [InnerSource Patterns](https://patterns.innersourcecommons.org/) - Patterns for applying open source practices inside an organization. `catalog` `living`

## Cloud & Serverless

- ⭐ [AWS Cloud Design Patterns](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/introduction.html) - Implementations of circuit breaker, saga, strangler fig, transactional outbox, hexagonal architecture and other patterns. `catalog` `living`
- [Cloud Application Architecture Patterns](https://kgb1001001.github.io/cloudadoptionpatterns/) - Open, vendor-neutral pattern language behind the O'Reilly book by Kyle Brown, Bobby Woolf and Joseph Yoder. `book` `2025`
- [Google Cloud Well-Architected Framework](https://docs.cloud.google.com/architecture/framework) - Principles and recommendations across six pillars, plus AI and industry perspectives. `guide` `living`
- [Google Cloud Deployment Archetypes](https://docs.cloud.google.com/architecture/deployment-archetypes) - Comparison of zonal, regional, multi-regional, global, hybrid and multicloud archetypes with use cases and design considerations. `guide` `living`
- [Serverless Land Patterns](https://serverlessland.com/patterns) - Collection of serverless integration patterns with deployable templates. `catalog` `living`
- [Cloudflare Reference Architectures](https://developers.cloudflare.com/reference-architecture/) - Reference architectures, diagrams and design guides for edge, serverless, AI and zero trust workloads. `catalog` `living`
- [AWS SaaS Lens](https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/saas-lens.html) - Guidance on silo, pool and bridge tenant isolation patterns. `guide` `2023`
- [FinOps Framework](https://www.finops.org/framework/) - The FinOps Foundation's operating model of capabilities for understanding and optimizing cloud cost. `guide` `living`
- [Cloud Cost Hacking](https://hackernoon.com/cloud-cost-hacking-fc35fd19985d) - Patterns for reducing cloud costs. `guide` `2019`
- [Cloud Strategy](https://architectelevator.com/book/cloudstrategy/) - Gregor Hohpe's decision models for migration, multicloud and hybrid cloud architecture. `book` `2024`

## Microservices & Distributed Systems

- ⭐ [Microservices.io](https://microservices.io/patterns/) - Chris Richardson's pattern language for microservices, from service boundaries and sagas to deployment and observability. `catalog` `living`
- [Enterprise Integration Patterns](https://www.enterpriseintegrationpatterns.com/patterns/messaging/toc.html) - The 65 messaging patterns from Hohpe and Woolf. `catalog` `2003`
- [Patterns of Distributed Systems](https://martinfowler.com/articles/patterns-of-distributed-systems/) - Unmesh Joshi's catalog of consensus, replication and partitioning patterns. `catalog` `2023`
- [Amazon Builders' Library](https://builder.aws.com/learn/topics/builders-library) - Articles by senior Amazon engineers on retries, backoff, load shedding, shuffle sharding, idempotency and safe deployments. `guide` `living`
- [Jepsen Consistency Models](https://jepsen.io/consistency) - Reference map of transactional and single-object consistency models and the anomalies each one permits. `catalog` `living`
- [Patterns for API Design](https://api-patterns.org/) - Pattern language of 44 API design and evolution patterns. `catalog` `2022`
- [Google API Improvement Proposals](https://google.aip.dev/general) - Google's numbered API design rules, including patterns for pagination, long-running operations, field masks and soft delete. `spec` `living`
- [Zalando RESTful API and Event Guidelines](https://opensource.zalando.com/restful-api-guidelines/) - Open rulebook for REST and event design covering compatibility, pagination, deprecation and event types. `guide` `living`
- [The Twelve-Factor App](https://12factor.net/) - Methodology for building portable, scalable service applications. `guide` `2011`

## Data & Analytics

- ⭐ [Patterns of Data Engineering](https://www.dedp.online/) - Simon Späti's in-progress online book on data engineering design patterns. `book` `living`
- [Data Engineering Design Patterns](https://github.com/bartosz25/data-engineering-design-patterns-book) - Runnable examples for each pattern in Bartosz Konieczny's O'Reilly book on ingestion, idempotency, data quality and observability. `book` `2025`
- [Event Streaming Patterns](https://developer.confluent.io/patterns/) - Confluent's catalog of event, stream-processing, table and compositional patterns. `catalog` `living`
- [Apache Beam Common Pipeline Patterns](https://beam.apache.org/documentation/patterns/overview/) - Official batch and streaming pipeline patterns for file processing, side inputs, state and timers, caching and rate limiting. `catalog` `living`
- [Airflow Best Practices](https://airflow.apache.org/docs/apache-airflow/stable/best-practices.html) - Official Apache Airflow practices for writing, simplifying and testing orchestration DAGs. `guide` `living`
- [dbt Best Practices](https://docs.getdbt.com/best-practices) - Guides on project structure, materializations, metrics, real-time data and change data capture. `guide` `living`
- [Kimball Dimensional Modeling Techniques](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/) - About 80 named techniques for fact tables, dimensions and slowly changing data. `catalog` `2013`
- [Data Mesh Architecture](https://www.datamesh-architecture.com/) - Components, domain and ingestion patterns, and example tech stacks for data mesh. `guide` `living`
- [Open Data Contract Standard](https://bitol-io.github.io/open-data-contract-standard/latest/) - Linux Foundation standard for data contracts, covering schema, data quality, service levels and roles. `spec` `living`
- [Using Apache Iceberg on AWS](https://docs.aws.amazon.com/prescriptive-guidance/latest/apache-iceberg-on-aws/introduction.html) - Best practices for Iceberg read and write performance, storage, table maintenance and write concurrency. `guide` `2025`

## Databases

- ⭐ [Use The Index, Luke](https://use-the-index-luke.com/) - Markus Winand's free guide to SQL indexing and query performance across the major databases. `guide` `living`
- [Modern SQL](https://modern-sql.com/) - Markus Winand's guide to newer SQL features and their use cases, with per-database support charts. `guide` `living`
- [PostgreSQL: Don't Do This](https://wiki.postgresql.org/wiki/Don't_Do_This) - Community list of PostgreSQL anti-patterns, each with why not and when it is acceptable. `catalog` `living`
- [Squawk Rules](https://squawkhq.com/docs/rules) - The rules of a PostgreSQL migration linter, each documenting an unsafe schema change and its safe alternative. `tool` `living`
- [Strong Migrations](https://github.com/ankane/strong_migrations) - Catalog of dangerous migration operations for PostgreSQL, MySQL and MariaDB, each with the safe way to do it. `tool` `living`
- [MySQL for Developers](https://planetscale.com/learn/courses/mysql-for-developers/introduction/course-introduction) - PlanetScale's free course on MySQL schema design, indexing and query patterns such as cursor pagination and deferred joins. `guide` `2023`
- [MongoDB Schema Design Patterns](https://www.mongodb.com/docs/manual/data-modeling/design-patterns/) - Official documentation of MongoDB schema design patterns, with a companion anti-patterns section. `catalog` `living`
- [DynamoDB Data Modeling](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/data-modeling.html) - Official building-block patterns such as composite sort keys, sparse indexes and write sharding. `guide` `living`
- [Redis Patterns](https://redis.antirez.com/) - About 30 Redis patterns including distributed locking, rate limiting, delayed queues and vector search. `catalog` `living`

## DevOps, Containers & Platform

- ⭐ [Kubernetes Patterns](https://k8spatterns.com/) - Site for the O'Reilly book by Bilgin Ibryam and Roland Huß, with runnable examples for each pattern. `book` `2023`
- [DORA Capability Catalog](https://dora.dev/capabilities/) - The technical, process and cultural capabilities that DORA research links to software delivery performance. `catalog` `living`
- [MinimumCD Practice Guide](https://beyond.minimumcd.org/) - Phased migration path to continuous delivery with anti-patterns, defect fixes and a pipeline reference architecture. `guide` `living`
- [Patterns for Managing Source Code Branches](https://martinfowler.com/articles/branching-patterns.html) - Martin Fowler's catalog of branching and integration patterns. `catalog` `2020`
- [Infrastructure as Code](https://infrastructure-as-code.com/) - Site for the third edition of Kief Morris's book of patterns for structuring, testing and delivering infrastructure. `book` `2025`
- [GitOps Patterns](https://github.com/cloudogu/gitops-patterns) - Catalog of operator deployment, repository, promotion and wiring patterns for GitOps. `catalog` `living`
- [SLSA](https://slsa.dev/spec/v1.2/) - Supply-chain security specification with build and source tracks, levels and a threat catalog. `spec` `living`
- [CNCF Platforms White Paper](https://tag-app-delivery.cncf.io/whitepapers/platforms/) - Capabilities and patterns of internal developer platforms. `paper` `2023`
- [Team Topologies Key Concepts](https://teamtopologies.com/key-concepts) - The four team types and three interaction modes for organizing platform and stream-aligned teams. `guide` `living`
- [Google SRE Book](https://sre.google/sre-book/table-of-contents/) - Free book on reliability practices such as load balancing, overload handling and preventing cascading failures. `book` `2016`

## Security

- ⭐ [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) - Concise guidance on authentication, session management, input validation and many other topics. `guide` `living`
- [OWASP Application Security Verification Standard](https://asvs.owasp.org/) - Catalog of verifiable security requirements for designing, building and testing applications. `spec` `2025`
- [OWASP Top 10](https://top10.owasp.org/2025/) - The ten most critical web application security risks. `catalog` `2025`
- [OWASP Top 10 Proactive Controls](https://top10proactive.owasp.org/) - The ten security techniques every project should build in. `guide` `2024`
- [Open Security Architecture](https://www.opensecurityarchitecture.org/patterns/) - More than 50 security architecture patterns mapped to NIST 800-53 controls. `catalog` `living`
- [Building Secure and Reliable Systems](https://google.github.io/building-secure-and-reliable-systems/raw/toc.html) - Free Google book on designing for least privilege, understandability, resilience and recovery. `book` `2020`
- [NIST SP 800-207 Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final) - Zero trust tenets, logical components, deployment models and use cases. `paper` `2020`
- [CNCF Cloud Native Security Whitepaper](https://tag-security.cncf.io/community/resources/security-whitepaper/v2/cloud-native-security-whitepaper/) - Security controls across the develop, distribute, deploy and runtime phases of cloud native systems. `paper` `2022`
- [MITRE D3FEND](https://d3fend.mitre.org/) - Knowledge graph of defensive countermeasures organized by tactics such as harden, detect, isolate and restore. `catalog` `living`
- [AWS Well-Architected Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html) - Best practices for identity, detection, data protection, infrastructure protection and incident response. `guide` `living`

## Books

- ⭐ [Head First Design Patterns](https://wickedlysmart.com/head-first-design-patterns/) - Visual, beginner-friendly introduction to the core patterns. `book` `2020`
- [Design Patterns: Elements of Reusable Object-Oriented Software](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-9780201633610) - The original catalog of 23 patterns. `book` `1994`
- [Agentic Design Patterns](https://books.google.com/books/about/Agentic_Design_Patterns.html?id=QqR20QEACAAJ) - Antonio Gulli's book of 21 agent patterns, one chapter each, with code. `book` `2025`
- [Software Architecture Patterns, Antipatterns, and Pitfalls](https://nealford.com/books/sapa.html) - Richards, Ford and Gandhi's catalog of about 25 architecture patterns plus antipatterns and pitfalls, each rated on its trade-offs. `book` `2026`
- [Fundamentals of Software Architecture](https://fundamentalsofsoftwarearchitecture.com/) - Richards and Ford's survey of architecture styles and characteristics, in its second edition. `book` `2025`
- [Learning Domain-Driven Design](https://vladikk.com/page/books/) - Vlad Khononov's guide to the strategic and tactical patterns of domain-driven design. `book` `2021`
- [Designing Data-Intensive Applications](https://martin.kleppmann.com/2026/03/24/designing-data-intensive-applications-2e.html) - Kleppmann and Riccomini's reference on replication, partitioning, transactions and stream processing, in its second edition. `book` `2026`
- [Release It!](https://pragprog.com/titles/mnee2/release-it-second-edition/) - Michael Nygard's stability patterns and anti-patterns for production systems. `book` `2018`
- [Building Microservices](https://samnewman.io/books/building_microservices_2nd_edition/) - Sam Newman's guide to microservice design. `book` `2021`
- [SQL Antipatterns](https://pragprog.com/titles/bksqla/sql-antipatterns/) - Bill Karwin's catalog of common database design and query mistakes. `book` `2022`

## Other Awesome Lists
- Other amazingly awesome lists can be found in the [awesome](https://github.com/sindresorhus/awesome) list.

## Contributing
- Your contributions are always welcome! Please read the [contribution guidelines](contributing.md) first.

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0) 

To the extent possible under law, [Dov Amir](https://github.com/DovAmir) has waived all copyright and related or neighboring rights to this work.
