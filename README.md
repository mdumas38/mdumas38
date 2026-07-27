## Mason Dumas

Forward-deployed engineer. I embed with the teams doing manual operational work, map the workflow end to end, and ship the automation that removes it.

Most recently I built an LLM tool-use triage engine for a support-to-engineering escalation path — a scoped tool registry over Loki, Aurora PostgreSQL, and S3, with per-workflow allowlists, typed inputs and outputs, and explicit uncertainty in every result. Investigation time for covered issue classes dropped from roughly 20–60 minutes to 5–15.

Before that, ten years across supply-chain, warehouse, and back-office finance systems: inventory state, order lifecycles, CRM-to-finance reconciliation, and the silent pipeline failures nobody notices until the numbers disagree.

**What I care about:** agent runs that stay reviewable. Bounded execution, audit trails, explicit uncertainty over confident guessing, and automation that survives contact with real operational mess.

### Public work

| Repo | What it is |
|---|---|
| [compass](https://github.com/mdumas38/compass) | Go CLI workflow engine — multi-step processes with explicit state transitions and structured execution logs |
| [gate](https://github.com/mdumas38/gate) | Validation and boundary enforcement — check inputs, state transitions, and outputs before they propagate |
| [warden](https://github.com/mdumas38/warden) | Invariant monitoring and bounded recovery — TTL and ownership checks, demotion instead of silent deletion |
| [anthropic-kernel-exploration](https://github.com/mdumas38/anthropic-kernel-exploration) | Where low-level kernel optimization stops being the interesting part of the problem |

The first three are v0 reference implementations of the guardrail patterns I reach for when putting agents near production systems.

### Elsewhere

- [masondumas.dev](https://masondumas.dev) — selected work
- [linkedin.com/in/masondumas](https://linkedin.com/in/masondumas)
- mdumas38@gmail.com

**Stack:** Python · Go · SQL · TypeScript/Node · PostgreSQL · BigQuery · Kubernetes · AWS
