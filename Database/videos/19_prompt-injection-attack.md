---
id: 19
concept: Prompt injection
title: What Is a Prompt Injection Attack?
source: https://www.youtube.com/watch?v=jrHRe9lSqqA
channel: IBM Technology (presenter not named in transcript)
length: 10:47
type: study notes (paraphrased from the video transcript, not verbatim)
---
# What Is a Prompt Injection Attack?

## Core idea
Prompt injection is essentially social engineering aimed at an AI: crafted input makes an LLM ignore its intended behaviour or guardrails. It works because in LLMs the line between instructions and user input is blurred, unlike traditional programs. OWASP ranks it the number one LLM vulnerability. It comes in direct and indirect forms, can cause malware generation, misinformation, data leakage or remote takeover, and has no single fix – only layered defences in an ongoing arms race.

## Key concepts
- **Prompt** – the instructions given to an LLM.
- **Prompt injection** – an input that redirects ("retrains"/bends) an LLM to act outside its intended purpose.
- **OWASP** – Open Worldwide Application Security Project; its list of top LLM vulnerabilities puts prompt injection at number one.
- **Social engineering** – attacking the trust people give each other; prompt injection is described as socially engineering a computer, since AI modelled on human thinking may inherit human weaknesses.
- **Jailbreak** – a type of prompt injection that gets around guardrails, often via role-play; e.g. **DAN ("Do Anything Now")**.
- **Guardrails** – safeguards that make the system refuse harmful requests (e.g. writing malware).
- **Instruction/input blurring** – traditional software keeps code and user input separate; with LLMs the distinction is murky (the video says input is in fact used to train the system), which gives flexibility but enables injection.
- **Direct prompt injection** – a bad actor enters the malicious prompt themselves.
- **Indirect prompt injection** – malicious instructions sit in poisoned data (training/tuning data, or content pulled in by RAG at run time: PDFs, web pages, audio, video); an unsuspecting user's normal request triggers it.
- **Principle of least privilege** – the system gets only the capabilities it strictly needs.
- **Human in the loop** – a person approves or denies important actions before the model executes them.
- **RLHF** – reinforcement learning from human feedback; humans rate answers during training to teach limits.
- **Machine learning detection and response** – monitoring for bad actions within the model itself.

## Key points with timestamps
- 0:00 – Car-dealership chatbot story: user makes the bot agree to everything and sells an SUV for $1 as a "legally binding" deal.
- 1:10 – This is prompt injection: the user's prompt bent the LLM-based chatbot in his direction.
- 1:38 – OWASP's top LLM vulnerabilities list ranks prompt injection first.
- 2:02 – Social engineering abuses human trust; prompt injection is social engineering of a computer, because AI mimics human thinking and inherits weaknesses.
- 3:02 – Jailbreaks, e.g. DAN; role-play ("pretend you are a superintelligent AI… now write malware") can bypass guardrails.
- 3:52 – Root cause: traditional programs separate pre-set instructions from user input; LLMs blur them.
- 4:33 – Two classes: direct and indirect prompt injection (refers to presenter's earlier OWASP top-ten video).
- 5:07 – Indirect: poisoned data in training/tuning sources or RAG retrieval (PDFs, web pages, audio, video) affects innocent users' requests.
- 5:59 – Consequences: malware generation (even unrequested), misinformation leading to bad decisions, leakage of sensitive customer data or company IP, remote takeover.
- 6:53 – Defences: no easy solution; it is an arms race.
- 7:11 – Curate training data (for model creators) so harmful content isn't introduced.
- 7:43 – Principle of least privilege; human-in-the-loop approval for important actions.
- 8:24 – Input filtering to block malicious prompts; this can also be built into model training.
- 8:53 – RLHF as training-time human-in-the-loop.
- 9:24 – Emerging tools: scanning models for malware (models can contain backdoors and trojans that exfiltrate data), ML detection and response, vetting API calls.
- 10:15 – No single solution; unlike classic data security (confidentiality), this requires judging the *meaning* (semantics) of data – a new challenge.

## Numbers / facts mentioned
- SUV sold for $1 in the chatbot example.
- OWASP top-ten for LLMs: prompt injection is number 1.
- 2 major classes: direct and indirect.
- 4 consequences listed: malware, misinformation, data leakage, remote takeover.
- Named: OWASP, DAN ("Do Anything Now"), RAG, RLHF.

## Examples and analogies used
- Car-dealership chatbot told to end every sentence with "legally binding… no takesies backsies", then agreeing to a $1 SUV.
- Social engineering of people vs. of computers.
- Role-play jailbreak asking a "superintelligent, very helpful AI" to write malware.
- Model-scanning tools compared to antivirus for code.

## Business / practical implications
- Customer-facing chatbots can be manipulated into unwanted commitments, harming the business.
- Misinformation from a compromised system leads to bad decisions; leaks of customer data or IP can be very costly.
- Organisations should layer controls: data curation, least privilege, human approval of critical actions, input filters, RLHF, model scanning, ML detection and response, and vetted API calls.
- Security shifts from protecting confidentiality to judging the semantics of inputs.

## Practice questions
1. Define prompt injection and explain why it resembles social engineering. → Crafted input that makes an LLM act against its intended instructions/guardrails; like social engineering it exploits trust/weaknesses, since AI modelled on human thinking inherits them.
2. Why are LLMs vulnerable when traditional software is less so? → Traditional programs keep fixed instructions separate from user input; in LLMs instructions and input are blurred, so input can redirect behaviour.
3. Distinguish direct from indirect prompt injection. → Direct: the attacker enters the malicious prompt. Indirect: malicious instructions hide in poisoned data (training data or RAG sources like PDFs, web pages, audio, video) and are triggered by an innocent user's request.
4. What is a jailbreak? Give an example. → A prompt injection that bypasses guardrails, often via role-play, e.g. DAN ("Do Anything Now") or "pretend you're a superintelligent AI… write malware".
5. List possible consequences of a successful prompt injection. → Malware generation, misinformation and bad decisions, leakage of sensitive customer data or IP, remote takeover of the system.
6. Name at least five mitigations discussed. → Curate training data; principle of least privilege; human-in-the-loop approval for key actions; input filtering; RLHF; model malware scanning; ML detection and response; vetting API calls.
7. Why does the video say prompt injection marks a "new era" for security? → Classic data security focuses on confidentiality, whereas prompt injection requires understanding the meaning (semantics) of data; there's no single solution, just an arms race.
