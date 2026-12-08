# AI Job Interview Simulator

Course assignment (AI in accounting & business, SDU): a simulator that interviews you for an
entry-level business role involving AI, using the course materials as the knowledge base.

## Project version (local, Claude)
Open this folder as a project in Claude (Claude Code / Claude desktop) and type **"start interview"**.

- `AGENTS.md` – project instructions (trigger, knowledge base, rules). `CLAUDE.md` imports it.
- `.claude/skills/interview-simulator/SKILL.md` – the interview procedure: ~5 minutes, one question
  at a time, basic → intermediate → business application → critical/diagnostic, then feedback on
  strengths, knowledge gaps, incorrect answers and what to review.
- `Database/` – knowledge base: paraphrased study notes on Karpathy's *Deep Dive into LLMs*, the 24
  IBM Technology videos and Anthropic Academy's *AI Capabilities and Limitations* (readings,
  interactive pages and lesson videos), plus the course learning objectives. See `Database/INDEX.md`.
- `transcripts/` – every interview is saved here.

## Website version
`website/` – a simple page (`index.html`) plus a PHP proxy (`api.php`) to Claude Haiku 5.5.
Asks one basic and one harder question, waits for each answer, then gives feedback.
The API key is stored only in `config.php` on the server (git-ignored). See `website/README.md`.
