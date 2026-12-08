---
id: 11
concept: Tool calling
title: What is Tool Calling? Connecting LLMs to Your Data
source: https://www.youtube.com/watch?v=h8gMhXYAv1k
channel: IBM Technology (presenter not named in transcript)
length: 4:45 (approx)
type: study notes (paraphrased from the video transcript, not verbatim)
---
# What is Tool Calling? Connecting LLMs to Your Data

> Note: the transcript appears auto-generated and contains garbled phrases (e.g., "medical calling" for "embedded tool calling", "delete all execution" which appears to mean "handle the tool execution"). Interpretations below follow the clear context.

## Core idea
Tool calling lets an LLM become aware of real-time data (databases, APIs, code) by having the client application send the user's messages together with tool definitions; the LLM recommends which tool to call, the application executes it and returns the result, and the LLM interprets it to give the next tool call or a final answer. In "traditional" tool calling the LLM can hallucinate or produce incorrect tool calls; "embedded" tool calling puts a library/framework between the app and the LLM that holds the tool definitions and executes (and retries) tool calls, reducing these problems.

## Key concepts
- **Tool calling** – technique that makes an LLM context-aware of real-time data (databases, APIs), typically used via a chat interface.
- **Tool definition** – created by the application developer; contains: the tool **name**, a **description** (how/when to use it), and the **input parameters** needed to call it.
- **Tools** – can be anything: APIs, databases, or code run through a code interpreter.
- **Traditional tool calling** – client app sends messages + tool list to the LLM; LLM recommends a tool call; the app executes it and returns the result; LLM interprets it (next tool or final answer).
- **Embedded tool calling** – a library/framework sits between the application and the LLM, holding both the tool definitions and the tool execution; it appends tools to the message, executes the LLM's chosen calls, retries if needed and returns the final answer.

## Key points with timestamps
- 0:00 – Tool calling makes the LLM aware of real-time data (databases, APIs), usually through chat.
- 0:12 – Setup: client application on one side, LLM on the other.
- 0:23 – App sends messages plus a list of tool definitions to the LLM.
- 0:34 – LLM looks at both and recommends a tool to call.
- 0:46 – App calls the tool and sends the result back; LLM interprets it and returns either the next tool to call or a final answer.
- 0:56 – The application is responsible for writing the tool definitions (name, description, input parameters).
- 1:25 – Tools can be APIs, databases or code via a code interpreter.
- 1:38 – Example: "temperature in Miami?" with a weather API tool; LLM says how to call it; app calls API; returns 71 degrees; LLM answers that the weather is nice, 71 degrees.
- 2:33 – Downsides of traditional tool calling: LLM can hallucinate or make up incorrect tool calls.
- 2:52 – Embedded tool calling: a library/framework between app and LLM.
- 3:20 – Library holds tool definitions and tool execution.
- 3:38 – Message goes through the library, which appends tool definitions; LLM's tool call goes to the library (not the app/user), which executes it.
- 4:11 – Library returns the final answer (71 degrees in Miami).
- 4:18 – Claimed benefit: library handles execution and retries tool calls, which helps prevent hallucination.
- 4:28 – Recap: traditional vs embedded tool calling; tools can be APIs, databases or code.

## Numbers / facts mentioned
- Example temperature: 71 degrees in Miami.
- Three parts of a tool definition: name, description, input parameters.

## Examples and analogies used
- Weather in Miami via a weather API tool (used for both traditional and embedded flows).

## Business / practical implications
- Connecting LLMs to company data (APIs, databases) requires well-written tool definitions; descriptions guide when/how a tool is used.
- Using a framework/library for embedded tool calling can make execution more reliable (retries, fewer incorrect calls) than handling raw tool calls in the app.

## Practice questions
1. What is tool calling? → A technique where an LLM is given tool definitions alongside messages so it can recommend calls to tools (APIs, databases, code) to access real-time data.
2. Describe the traditional tool-calling flow. → App sends messages + tool list → LLM recommends a tool call → app executes the tool → result returned to LLM → LLM gives next tool call or final answer.
3. What does a tool definition contain? → Tool name, description (how/when to use), and input parameters.
4. Does the LLM itself execute the tool in traditional tool calling? → No; it only recommends the call. The client application executes it and returns the result.
5. What are the downsides of traditional tool calling? → The LLM may hallucinate or generate incorrect tool calls.
6. How does embedded tool calling differ? → A library/framework between app and LLM holds tool definitions and executes tool calls (with retries), returning the final answer to the app.
7. Give the video's example. → "What is the temperature in Miami?" + weather API tool → API returns 71 degrees → LLM answers it is nice, 71 degrees.
