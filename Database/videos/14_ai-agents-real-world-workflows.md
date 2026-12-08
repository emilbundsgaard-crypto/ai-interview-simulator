---
id: 14
concept: Business workflows
title: Building AI Agents for Real-World Problems & Workflows
source: https://www.youtube.com/watch?v=4Vg2aVtrX8k
channel: IBM Technology (presenter not named in transcript)
length: 7:40 (approx)
type: study notes (paraphrased from the video transcript, not verbatim)
---
# Building AI Agents for Real-World Problems & Workflows

## Core idea
Building an agent is not the hard part; making it work in production is. Real-world problems are complex, constrained and interconnected, so many agents that impress in demos fall short. Successful agents are not standalone decision makers but coordination layers that keep context, orchestrate actions across systems, enforce rules and hand control to humans when needed. The video shows four recurring workflow patterns and concludes that effective agents are narrowly scoped, integrated, rule-following and human-in-the-loop.

## Key concepts
- **Core challenges of real-world agent problems**: (1) span multiple systems, (2) involve policies, approvals and rules, (3) must fit existing workflows, (4) a human should always be in the loop.
- **Agent as coordination layer** – maintains context, orchestrates actions across systems, enforces rules, decides when to hand control to a human.
- **Pattern 1 – Multi-system orchestration** – coordinating a sequence of actions across systems while managing state, timing, rules and exceptions; triggered when a single event starts a multi-step workflow with dependencies.
- **Pattern 2 – Policy-governed action execution** – risk, rules and access control determine which actions the system may take; for incoming requests of varying sensitivity/impact.
- **Pattern 3 – Exception handling in well-defined processes** – the "happy path" is easy; value lies in consistently processing predictable flows and surfacing exceptions (missing/mismatched data, non-standard conditions) for human review.
- **Pattern 4 – Triage and routing at scale** – prioritising attention under high volume: analyse/categorise requests, route to teams, suggest responses from historical data.
- **Explicit control boundaries** – predictable system behaviour with humans stepping in exactly where the rules require.

## Key points with timestamps
- 0:00 – Excitement and impressive demos of agents that plan, reason and act across tools.
- 0:16 – The real question is what makes agents effective in real-world environments.
- 0:26 – Many agents fall short in production because real problems are complex, constrained and interconnected – not because the technology is incapable.
- 0:49 – Four shared challenges: multiple systems; policies/approvals/rules; fit into existing workflows; human in the loop.
- 1:11 – Successful agents act as coordination layers, not standalone decision makers.
- 1:35 – Pattern 1: coordinating sequences across systems with state, timing, rules, exceptions.
- 2:04 – Example: employee onboarding – provisioning access/entitlements, ordering resources, scheduling initial activities, assigning and tracking trainings.
- 2:32 – Agents don't replace people; they use context signals (role, location, start date) to sequence actions, monitor workflow state, flag deviations. Hard part is reliable orchestration under policy and timing constraints, not reasoning.
- 3:02 – Pattern 2: policy-governed action execution.
- 3:23 – Example: IT support – password, software/hardware requests, ticketing and routing.
- 3:45 – Some requests low-risk and well-defined; others need validation, approval, escalation.
- 3:55 – Effective agent interprets request intent (transcript says "interrupts", likely "interprets"), evaluates applicable policies, auto-executes permitted actions, escalates ambiguous/high-risk cases → explicit control boundaries.
- 4:25 – Pattern 3: well-defined processes where exceptions are the challenge.
- 4:33 – Example: invoice processing / order management – extract structured data, match against existing records, validate against rules, route approval, update downstream systems (happy path).
- 5:13 – Real complexity: missing data, mismatched data, non-standard conditions; agent handles predictable flow and surfaces exceptions to humans.
- 5:33 – Pattern 4: triage and routing of large volumes of incoming work.
- 5:40 – Example: customer service – analyse and categorise requests, route to teams, suggest responses from historical data; humans still resolve issues, agents keep priority/context/routing consistent at scale.
- 6:26 – Common characteristics: narrowly scoped, orchestrate across systems, apply rules, rely on context signals (transcript garbled: "relate its signals"), human in the loop, designed for integration not isolation.
- 7:05 – They feel like well-designed components of a larger architecture, not flashy AI features.
- 7:13 – Real power lies in alignment with real workflows, limits and control structures (transcript reads "is in the autonomy" – the intended meaning appears to be that power lies not in autonomy but in alignment; unclear).
- 7:23 – Agents designed around coordination, rules and accountability become reliable production components.

## Numbers / facts mentioned
- Four core challenges; four workflow patterns (orchestration, policy-governed execution, exception handling, triage/routing).
- No specific figures, models or papers mentioned.

## Examples and analogies used
- Employee onboarding (multi-system orchestration).
- IT support requests: passwords, software, hardware, ticketing (policy-governed execution).
- Invoice processing and order management (exception handling).
- Customer service triage (routing at scale).

## Business / practical implications
- Directly relevant to accounting: in invoice processing the agent extracts, matches (e.g., to existing records), validates against rules, routes approvals and updates downstream systems; humans review only exceptions such as missing or mismatched data.
- Design agents around existing workflows, policies and approval structures; define clear control boundaries and escalation rules.
- Agents augment rather than replace staff (onboarding, IT, customer service).
- Narrow scope and integration matter more than broad autonomy for production reliability.

## Practice questions
1. Why do many AI agents fail when moving from demo to production? → Because real-world problems are complex, constrained and interconnected (multiple systems, policies, workflows, human oversight), not because the technology is incapable.
2. What does it mean that a successful agent is a "coordination layer"? → It maintains context, orchestrates actions across systems, enforces rules and decides when to hand control to a human, rather than acting as a standalone decision maker.
3. Describe the multi-system orchestration pattern with the onboarding example. → One event triggers a multi-step workflow with dependencies; the agent uses role, location and start date to sequence provisioning, resource ordering, scheduling and training, monitors state and flags deviations.
4. How should an agent behave in policy-governed IT support? → Interpret intent, evaluate policies, auto-execute low-risk permitted actions, escalate ambiguous or high-risk cases (explicit control boundaries).
5. In invoice processing, what is the happy path and where is the real complexity? → Extract structured data, match to records, validate against rules, route approval, update downstream systems; complexity lies in missing/mismatched data and non-standard conditions, which are surfaced for human review.
6. What does the agent do in customer service triage, and what remains with humans? → Categorises, routes and suggests responses from historical data consistently at scale; humans still resolve the issues.
7. List the common characteristics of successful real-world agents. → Narrowly scoped, orchestrate across systems, apply rules, use context signals, keep a human in the loop, designed for integration rather than isolation.
