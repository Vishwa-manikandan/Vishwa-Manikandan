# Vishwa Manikandan

**AI Engineer · Backend and full-stack development**  
[GitHub profile](https://github.com/Vishwa-manikandan) · Open to remote opportunities

I build AI applications that help people investigate failures, organize work and review proposed actions. I focus on the boundaries between model output, application logic and human approval.

## Technical skills

| Area | Tools and methods |
| --- | --- |
| Applied AI | LangGraph, Ollama, tool calling, labelled evaluations |
| Backend | Python, FastAPI, SQLAlchemy, PostgreSQL, Convex |
| Frontend | TypeScript, React, Next.js, product design |
| Operations and testing | Docker, Prometheus, Loki, pytest, Playwright, GitHub Actions |

## Selected engineering projects

### [Infra-Ops](https://github.com/Vishwa-manikandan/agentic-infra-ops) · Agent systems

- Connected service metrics and logs to a local investigation agent. The graph checks proposed explanations against log evidence and limits retries.
- Separated restart policy from model output and required human approval. The [incident walkthrough](https://github.com/Vishwa-manikandan/agentic-infra-ops/blob/main/ENGINEERING_DECISIONS.md) explains why restoring service can leave a recurring fault unresolved.

### [Auto-Reporter](https://github.com/Vishwa-manikandan/auto-reporter-slack-teams) · Evaluation and data extraction

- Built a reporting workflow that traces extracted tasks, blockers and decisions to Slack messages.
- Compared a deterministic extractor with one local Llama 3.2 run on [25 synthetic threads](https://github.com/Vishwa-manikandan/auto-reporter-slack-teams/blob/main/eval/THREADS.md). Both found 15 of 19 labelled items. The rules produced one false positive and the model produced nine.

### [Orbit AI](https://github.com/Vishwa-manikandan/orbit-ai) · Full-stack product engineering

- Combined inbox, calendar and follow-up workflows with explicit approval for outbound actions.
- Used [server-side draft checks](https://github.com/Vishwa-manikandan/orbit-ai/blob/main/convex/google.ts) to reject stale approvals and duplicate send attempts. Browser tests use local substitutes for Google and model calls.

### [Securebox](https://github.com/Vishwa-manikandan/Secure-Box) · Backend and developer tools

- Built a static review workflow that accepts repositories and archives, tracks findings and exports patches.
- Kept edits in a private workspace and checked the source file before applying a proposed change. [Verification criteria](https://github.com/Vishwa-manikandan/Secure-Box/blob/main/ENGINEERING_DECISIONS.md) document the limits of rescanning.
