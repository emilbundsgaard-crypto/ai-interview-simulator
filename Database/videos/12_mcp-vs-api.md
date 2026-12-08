---
id: 12
concept: MCP and APIs
title: MCP vs API: Simplifying AI Agent Integration with External Data
source: https://www.youtube.com/watch?v=7j1t3UZA1TY
channel: IBM Technology (presenter not named in transcript)
length: 13:10 (approx)
type: study notes (paraphrased from the video transcript, not verbatim)
---
# MCP vs API: Simplifying AI Agent Integration with External Data

## Core idea
LLMs need external data, services and tools; traditionally this was done through APIs. The Model Context Protocol (MCP), an open standard introduced by Anthropic in late 2024, standardises how applications give context and tools to LLMs/AI agents. Both are client-server abstraction layers, but MCP is purpose-built for AI, supports dynamic runtime discovery and a uniform interface, whereas APIs are general-purpose and each is unique. In practice they are complementary layers: many MCP servers simply wrap existing APIs.

## Key concepts
- **API (application programming interface)** – a defined set of rules/protocols for requesting information or services from another system; acts as an abstraction layer so the client need not know the server's internals, only how to format requests and read responses.
- **RESTful API** – the most ubiquitous API style ("web default"); communicates over HTTP using standard methods: GET (retrieve), POST (create), PUT (update), DELETE (remove); responses often in JSON.
- **MCP (Model Context Protocol)** – open standard protocol that standardises connections between AI applications, LLMs and external data sources/tools.
- **MCP host** – the application that runs one or more MCP clients (laptop in the analogy).
- **MCP client** – opens a JSON-RPC 2.0 session via the MCP protocol to an MCP server.
- **MCP server** – exposes capabilities (e.g., database, code repository, email server access); executes the underlying function when a tool is invoked.
- **Primitives** (advertised by MCP servers):
  - **Tools** – discrete actions/functions the AI can call (e.g., get weather, create event); server advertises each tool's name, description and input/output schema.
  - **Resources** – read-only data items/documents the client can retrieve on demand (text files, database schemas, file contents).
  - **Prompt templates** – predefined templates with suggested prompts.
- **Dynamic discovery** – an MCP client can ask a server at runtime what it can do (machine-readable catalog: tools/list, resources/list, prompts/list) and adapt without redeploying code.
- **Two needs MCP addresses for AI agents** – (1) providing contextual data, (2) enabling tool use/actions.

## Key points with timestamps
- 0:00 – LLMs need external data/services/tools; historically via APIs.
- 0:14 – MCP introduced by Anthropic in late 2024 as an open standard; standardises how apps provide context to LLMs.
- 0:44 – Analogy: MCP is like a USB-C port for AI applications.
- 1:44 – Architecture: MCP host runs MCP clients; each client opens a JSON-RPC 2.0 session to MCP servers (client-server relationship).
- 2:13 – Servers expose capabilities (database, code repository, email server).
- 2:36 – Analogy mapping: laptop = host, USB-C connection = MCP protocol, peripherals = servers.
- 2:59 – MCP addresses two needs of AI agents: contextual data (documents, knowledge-base entries, DB records) and tools/actions (web search, external service calls, calculations).
- 3:49 – Server advertises primitives: tools, resources, prompt templates.
- 4:29 – When the LLM invokes a tool via the client, the server executes the underlying function.
- 5:06 – Not all servers use all three primitives; many currently focus on tools.
- 5:17 – Agents query servers at runtime to discover capabilities and use them uniformly; new functionality without redeploying code.
- 5:45 – APIs defined; let developers integrate external capabilities instead of building from scratch (e.g., payment API on an e-commerce site).
- 6:06 – API as abstraction layer between client and server.
- 6:40 – REST APIs over HTTP; GET/POST/PUT/DELETE.
- 7:24 – Library example endpoints: GET /books/123, POST /loans; responses often JSON.
- 7:54 – Many commercial LLMs are offered over REST (JSON prompt in, JSON completion out); agents may use REST for web search or internal company services.
- 8:12 – Similarities: both client-server; MCP client sends e.g. tools/call; both abstract away internals; both simplify integration.
- 9:12 – Difference 1: MCP purpose-built for LLM apps vs APIs general-purpose (not designed with AI in mind).
- 10:03 – Difference 2: dynamic discovery in MCP; REST APIs usually lack runtime discovery, so clients must be updated by developers when APIs change.
- 10:55 – Difference 3: standardised interface – every MCP server speaks the same protocol; each API has its own endpoints, parameter formats and authentication. Five REST APIs may need five adapters; five MCP servers answer the same calls ("build once, integrate many").
- 11:37 – Many MCP servers are wrappers around existing APIs (e.g., GitHub MCP server exposes tools like repository/list and translates calls into GitHub REST API requests).
- 12:28 – MCP and APIs are layers in the AI stack, not adversaries.
- 12:42 – MCP servers exist for file systems, Google Maps, Docker, Spotify and a growing list of enterprise data sources.

## Numbers / facts mentioned
- MCP introduced by Anthropic in late 2024.
- JSON-RPC 2.0 sessions between client and server.
- Three primitives: tools, resources, prompt templates.
- Catalog endpoints: tools/list, resources/list, prompts/list; invocation: tools/call.
- REST methods: GET, POST, PUT, DELETE.
- Example: 5 REST APIs → possibly 5 adapters vs 5 MCP servers with identical calls.
- MCP servers named: GitHub, file systems, Google Maps, Docker, Spotify.

## Examples and analogies used
- USB-C port: laptop (host) with monitor, external disk and power supply (servers) all working via a common standard, regardless of manufacturer.
- Weather service exposing a get-weather tool; calendar service exposing a create-event tool.
- E-commerce site using a payment API for credit card payments.
- Library REST API: GET /books/123 to fetch details, POST /loans to borrow.
- GitHub MCP server wrapping the GitHub REST API.

## Business / practical implications
- MCP reduces integration effort: one standard interface instead of custom adapters per service.
- Agents can pick up new capabilities automatically without code redeployment.
- Existing company APIs/internal REST services can be exposed to AI agents by wrapping them as MCP servers; MCP complements rather than replaces APIs.

## Practice questions
1. What is MCP and who introduced it? → An open standard protocol (Anthropic, late 2024) that standardises how AI applications/LLMs connect to external data and tools.
2. Describe MCP's architecture. → An MCP host runs MCP clients; each client opens a JSON-RPC 2.0 session to MCP servers, which expose capabilities.
3. Name and explain the three MCP primitives. → Tools (callable actions/functions), resources (read-only data/documents), prompt templates (predefined suggested prompts).
4. What is a REST API and which HTTP methods does it use? → The common web API style over HTTP; GET retrieve, POST create, PUT update, DELETE remove; usually JSON responses.
5. Give two similarities between MCP and APIs. → Both are client-server architectures; both provide abstraction layers that hide implementation details and simplify integration.
6. Give three differences. → MCP is purpose-built for AI vs general-purpose APIs; MCP supports dynamic runtime discovery; MCP has a standardised interface while each API differs in endpoints, parameters, authentication.
7. Why are MCP and APIs called "layers" rather than competitors? → Many MCP servers wrap existing APIs (e.g., GitHub MCP server translating tool calls to GitHub REST requests), adding an AI-friendly interface on top.
