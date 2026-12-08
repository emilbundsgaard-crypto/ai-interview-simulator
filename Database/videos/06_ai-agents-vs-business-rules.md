---
id: 06
concept: Probabilistic versus deterministic outcomes
title: "AI Agents vs Business Rules: Which Should Make Decisions?"
source: https://www.youtube.com/watch?v=i1ZmNUbRGD4
channel: IBM Technology (presenter name not stated in transcript)
length: 10:08 (video length 10:25)
type: study notes (paraphrased from the video transcript, not verbatim)
---
# AI Agents vs Business Rules: Which Should Make Decisions?

## Core idea
Business rules and AI agents both automate decisions (e.g. approving a refund, flagging a transaction), but business rules are deterministic (fixed output for a given input) while LLM-based agents are probabilistic (sample from a distribution of likely answers). Rules suit well-defined, structured, auditable decisions; agents suit messy, unstructured or unanticipated cases needing judgment. The video concludes agents have not replaced rules – real systems often combine them in a hybrid flow with rules first, agent escalation, deterministic guardrails and human-in-the-loop.

## Key concepts
- **Business rule**: explicitly written logic made of conditions and an action (IF … AND … THEN …), executed in a **business rules engine**.
- **AI agent**: given a goal, context about the situation and access to tools it may call; it works out the steps itself rather than following written rules.
- **Deterministic**: output is a fixed function of the input; simple boolean logic, no guesswork – rules engines are deterministic.
- **Probabilistic**: output is drawn from a probability distribution over possible responses; same request can give different answers – agents are probabilistic because they are built on LLMs that predict next tokens from training patterns.
- **Hybrid approach**: running rules and agents together in one decision flow.
- **Escalation**: passing a request the rules can't decide to the AI agent.
- **Deterministic guardrails**: fixed checks applied to the agent's recommendation (e.g. thresholds routing to a human).
- **Human in the loop**: a person reviews the agent's judgment before the final decision when stakes are high.

## Key points with timestamps
- 0:00 – Both approaches automate decisions (refund approval, transaction flagging) but differently. Question: have agents superseded rules?
- 0:29 – Business rules run in a rules engine with logic a person explicitly wrote.
- 0:43 – Example rule: if order < 30 days old AND item not marked final sale THEN approve refund (conditions + action).
- 1:23 – An agent instead gets a goal, context and tools, and figures out the steps (e.g. given customer, order policy, order history – "you sort it out").
- 2:08 – Rules engines give consistent, predictable answers by checking conditions against facts (order 12 days old, not final sale → approve). Pure boolean logic = deterministic.
- 3:04 – Agents use LLMs that predict next tokens; they work from a probability distribution. Approve may be most likely, but deny still has some probability → probabilistic; same request twice can yield different calls.
- 4:02 – Summary: rules = deterministic, agent = probabilistic.
- 4:09 – Use rules when the decision is well-defined and logic can be specified in advance, inputs are structured and the right answer is known (refund policies, loan eligibility, insurance pricing tiers).
- 4:27 – In regulated work, the rule itself is the explanation – the engine points to the exact triggering condition → good for audits.
- 4:47 – Determinism aids testing: each branch can be unit tested and behaves the same in production.
- 5:00 – No model call → no AI inference cost.
- 5:09 – Use agents when logic can't be pre-written because the outcome depends on understanding context; inputs messy/unstructured or unanticipated.
- 5:30 – Dumbbells returned for being "too heavy" – judging a return reason's merit is agent territory.
- 5:58 – Trade-off: rules handle only what was anticipated and struggle with inputs nobody wrote a rule for; agents generalise from patterns.
- 6:14 – Answer: in many real systems, use both (hybrid).
- 6:37 – Hybrid flow: request → rules engine first, because rules are cheap and fast.
- 7:04 – Rules check against policy: clear in-policy case (12 days, not final sale, under auto-approve limit) → approve; clearly out of policy → decline. Most decisions are clear-cut like this.
- 7:49 – Only when rules can't decide is the request escalated to an AI agent.
- 8:03 – Escalation reason 1: data needs extra work – rules need clean structured facts, but requests may arrive with free text or a picture.
- 8:33 – Reason 2: agent can use tools – e.g. a vision model to inspect a photo of a defective blender, or querying the order system for purchase history; it decides which tools and in what order without a script.
- 9:03 – Agent's recommendation is not final: it passes through deterministic guardrails; e.g. approvals above a threshold go to human in the loop, below threshold straight to decision.
- 9:51 – Conclusion: agents haven't superseded rules but complement them where data is messy, judgment is needed, or tool calls can expand context.

## Numbers / facts mentioned
- 30 days – refund window in the example rule.
- 12 days – age of the example order.
- Example rule-suited domains: refund policies, loan eligibility checks, insurance pricing tiers.
- Video length ~10:25 (625 s).

## Examples and analogies used
- Refund rule (< 30 days, not final sale → approve).
- Agent given customer, order policy and order history and told to "sort it out".
- Customer returning dumbbells because they are too heavy.
- Vision model checking a photo of a defective blender.
- Hybrid flow diagram: request → rules engine → approve/decline, or escalate → agent (+tools) → guardrails → human in the loop (above threshold) → final decision.

## Business / practical implications
- Put deterministic rules first: cheap, fast, auditable, testable, no inference cost – handles the bulk of clear-cut cases.
- Reserve agents for exceptions: unstructured inputs, unanticipated cases, judgment calls.
- Never give a probabilistic agent the unchecked final word on high-stakes decisions: wrap with deterministic guardrails and human review above thresholds.
- Regulated settings/audits benefit from rules because the triggered condition is the explanation.

## Practice questions
1. What distinguishes a deterministic from a probabilistic decision system? → Deterministic: output is a fixed function of input (rules engine, boolean logic). Probabilistic: output sampled from a distribution of likely responses (LLM agent), so the same input may give different results.
2. Why are AI agents probabilistic? → They are built on LLMs that predict next tokens from training patterns and choose from a probability distribution rather than a fixed answer.
3. Give three advantages of business rules in regulated work. → Rule = explanation (points to triggering condition, good for audits); deterministic so each branch can be unit tested and behaves the same in production; no model call so no inference cost.
4. When should an AI agent be used instead of rules? → When logic can't be defined in advance because the outcome depends on context – messy/unstructured input or unanticipated cases needing judgment (e.g. dumbbells "too heavy").
5. Describe the hybrid decision flow. → Request goes to rules engine first (cheap/fast) → approve or decline clear cases; undecidable cases escalate to an agent that may use tools → its recommendation passes deterministic guardrails → above a threshold goes to a human in the loop → final decision.
6. Why run rules before the agent? → Rules are comparatively cheap and quick, and most decisions are clear-cut.
7. Name two reasons for escalating to an agent. → Data is unstructured/unclean (free text, pictures) and rules need structured facts; the agent can call tools (vision model, order system) chosen dynamically.
