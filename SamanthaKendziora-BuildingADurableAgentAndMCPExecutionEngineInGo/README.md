# Building a Durable Agent & MCP Execution Engine in Go

## Talk Description

AI agents can call tools, invoke APIs, and connect to remote systems through the Model Context Protocol (MCP). But most agentic frameworks aren't durable - if the process crashes mid tool call, execution is lost, context is gone, and the agent starts over from scratch. That’s costly. MCP makes this worse: a tool call isn't always a single round-trip. Servers can pause execution mid-call to request user input (aka elicitation) or trigger an LLM completion (aka sampling). Both of these are interactions that can suspend for minutes before resuming. A simple retry loop can't model these human interactions required, or the durability to resume the agent loop.

In this talk, we'll explore the fundamental building blocks backing our fully durable agent and MCP execution engine written in Go. We'll cover deterministic replay, checkpoint-based resumption, how the Virtual Actor pattern and Go’s primitives power the underlying durability engine, and how we embedded a transparent and built-in MCP durability worker.

You'll leave with a concrete understanding of what durable execution actually means and looks like in Go for Agents and MCP, and why it's the right foundation you need to run in production in the AI era that we find ourselves in today.

## Speaker Info

Samantha Kendziora is a Senior Software Engineer at Diagrid, where she works on the AI team building developer tooling for autonomous agents and mission-critical workflows. She is a maintainer across the core Dapr ecosystem, a graduated project of the Cloud Native Computing Foundation, including runtime, SDKs, and the Dapr Agents framework (Python) working across both the Go-based runtime and ecosystem integrations. She recently helped drive Dapr Agents to its official, stable v1.0.0 release, shaping APIs and advancing the developer experience for agent-based applications. In addition to her open-source work, Samantha contributes to the Diagrid platform, helping evolve Go-based microservices that power scalable, production-grade systems for AI workloads.

Prior to this, she built containerized computer vision applications for healthcare/smart cities and Go microservices for industrial edge environments for naval research. She is a published Go technical author, 2023 Society of Women Engineers Rising Technical Contributor Award recipient, organizer of the Women Who Go meetup in Austin, proud member of several of the Working Groups in the Linux Foundation Agentic AI Foundation (AAIF), and serves on the Texas State University Industry Advisory board as an advocate for empowering early-career and underrepresented engineers.

She has spoken at major conferences including:

- 2025 GopherCon US: Go with the (Work)Flow: AI-Driven Code Generation for Workflows
- 2024 GHC Level Up Lab (workshop): Spike Your Application Development Skills with Dapr
- 2023 OSS: A Guide to Dapr: Open Source APIs & SDKs for Developers
- 2022 GopherCon US: A Journey Through Integration Testing with Go - What Could Go Wrong?

Outside of work, Samantha enjoys staying active, working on various house projects, and attending technical events with her family of “gophers,” including her twin sister.

## Supporting Materials

- Dapr's durable execution runtime source on GitHub: [dapr/dapr](https://github.com/dapr/dapr)
- Dapr's workflow docs: [Dapr Workflows](https://docs.dapr.io/developing-applications/building-blocks/workflow/)
- Dapr's MCPServer docs: [Developing AI with Dapr](https://docs.dapr.io/developing-ai/mcp/)
- Presentation slide deck: [here](./slide_deck.pptx).
