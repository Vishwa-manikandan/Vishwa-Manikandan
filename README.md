![Vishwa Manikandan — AI engineer and full-stack developer](intro.svg)

**Open to remote roles in applied AI, backend engineering and full-stack product development.**

I work in Python and TypeScript, from the services that run an agent to the screens where people review its decisions. My product design background shapes how I show evidence, explain uncertainty and let people intervene.

[Engineering résumé](RESUME.md) · [Explore a service failure](https://github.com/Vishwa-manikandan/agentic-infra-ops/blob/main/ENGINEERING_DECISIONS.md) · [Compare rules with an LLM](https://github.com/Vishwa-manikandan/auto-reporter-slack-teams/blob/main/eval/THREADS.md)

**Try the interactive demos** · [Investigate a checkout failure](https://vishwa-agent-demos.funnycurio512.chatgpt.site/#ops) · [Schedule a meeting](https://vishwa-agent-demos.funnycurio512.chatgpt.site/#orbit)

Both simulations use fictional data. No sign-in or installation required.

## Selected work

[![Infra-Ops — investigate a service failure and review a restart](agentic-infra-ops.svg)](https://github.com/Vishwa-manikandan/agentic-infra-ops)

**[Infra-Ops](https://github.com/Vishwa-manikandan/agentic-infra-ops)** · Python, LangGraph, Ollama, Docker

A checkout service keeps failing. The agent checks its diagnosis against logs, asks an operator before restarting and waits for two healthy readings before closing the incident.

[Try Infra-Ops](https://vishwa-agent-demos.funnycurio512.chatgpt.site/#ops) · [Incident walkthrough](https://github.com/Vishwa-manikandan/agentic-infra-ops/blob/main/ENGINEERING_DECISIONS.md) · [Investigation code](https://github.com/Vishwa-manikandan/agentic-infra-ops/blob/main/infraops/agent/graph.py) · [Run the demo](https://github.com/Vishwa-manikandan/agentic-infra-ops#try-it)

---

[![Auto-Reporter — extract blockers and actions from Slack](auto-reporter-slack-teams.svg)](https://github.com/Vishwa-manikandan/auto-reporter-slack-teams)

**[Auto-Reporter](https://github.com/Vishwa-manikandan/auto-reporter-slack-teams)** · FastAPI, PostgreSQL, Slack, Ollama

On 25 synthetic Slack threads, the rules matched every expected label and owner in **20 threads**. A single Llama 3.2 run matched **14**. The model caught four cases the rules missed.

[Inspect the disagreements](https://github.com/Vishwa-manikandan/auto-reporter-slack-teams/blob/main/eval/THREADS.md) · [Try the offline demo](https://github.com/Vishwa-manikandan/auto-reporter-slack-teams#try-it-offline) · [Scoring code](https://github.com/Vishwa-manikandan/auto-reporter-slack-teams/blob/main/eval/run_eval.py)

---

[![Orbit AI — approve email and calendar actions](orbit-ai.svg)](https://github.com/Vishwa-manikandan/orbit-ai)

**[Orbit AI](https://github.com/Vishwa-manikandan/orbit-ai)** · TypeScript, Next.js, Convex, Playwright

What happens if you approve a draft on your phone and laptop at once? Orbit checks the draft version and claims the send on the server so the second request cannot send the same draft again.

[Try Orbit AI](https://vishwa-agent-demos.funnycurio512.chatgpt.site/#orbit) · [Follow a double approval](https://github.com/Vishwa-manikandan/orbit-ai/blob/main/ENGINEERING_DECISIONS.md) · [Send logic](https://github.com/Vishwa-manikandan/orbit-ai/blob/main/convex/google.ts) · [Browser tests](https://github.com/Vishwa-manikandan/orbit-ai#tests)

---

[![Securebox — inspect risky code and review proposed patches](Secure-Box.svg)](https://github.com/Vishwa-manikandan/Secure-Box)

**[Securebox](https://github.com/Vishwa-manikandan/Secure-Box)** · Python, FastAPI, SQLAlchemy, React

Securebox applies approved edits to a private copy and scans it again. The report distinguishes what the scan verified from what still needs application tests.

[Review a patch](https://github.com/Vishwa-manikandan/Secure-Box/blob/main/ENGINEERING_DECISIONS.md) · [Architecture](https://github.com/Vishwa-manikandan/Secure-Box/blob/main/docs/ARCHITECTURE.md) · [Test instructions](https://github.com/Vishwa-manikandan/Secure-Box#tests)
