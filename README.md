# Mahan Fakhimi

**Full-Stack AI Engineer** — LangGraph · Vercel AI SDK · TypeScript | Agent safety & evaluation

Solo-built a production-grade AI-agent e-commerce SaaS (FA/EN, RTL): 167K LOC, 100 governed tools, 13-rule safety gate, double-entry ledger, 2,500+ tests, 169 eval scenarios — plus 5 open-source developer tools and an upstream Vercel AI SDK fix merged in 44.5 hours.

> AI can write the code. The human must own the architecture.

## Featured projects

| Project | What it does | Key numbers |
|---|---|---|
| [nex-store](https://github.com/mahan-fk/nex-store-architecture) | Bilingual AI-agent e-commerce SaaS (private code, public case study) | 167K LOC · 100 tools · 13 deny rules · 2,500+ tests · 169 evals |
| [ai-sdk-stream-invariants](https://github.com/mahan-fk/ai-sdk-stream-invariants) | Validity + completeness checker for Vercel AI SDK UI message streams | 299 tests · 9/9 gate · 11 invariants · 5 real upstream bugs |
| [agent-trace-lab](https://github.com/mahan-fk/agent-trace-lab) | Offline forensic analyzer for OTel agent traces (origin / propagated / cancelled) | 9 commits · critical path · retry amplification |
| [langgraph-resume-guard](https://github.com/mahan-fk/langgraph-resume-guard) | Pre-merge guard for LangGraph JS graph changes (static diff + replay) | 7 commits · stalls · double-charge detection |
| [agent-eval-gate](https://github.com/mahan-fk/agent-eval-gate) | Deterministic record/replay gate for tool-calling agents (pass^k, flip detection) | 7 commits · per-language judge calibration |
| [fa-agent-robustness](https://github.com/mahan-fk/fa-agent-robustness) | Persian script variation in agent infra: token tax + 4 deterministic evals | 7 commits · digit-safe normalize() |

## Upstream contribution

Root-caused and fixed an event-ordering bug in Vercel's `@ai-sdk/langchain` adapter: issue [#21548](https://github.com/vercel/ai/issues/21548) → PR [#21552](https://github.com/vercel/ai/pull/21552) (merged, co-authored 4/5 commits), shipped as `@ai-sdk/langchain` 3.0.119 + v6 backport 2.0.302 — **~44.5 hours from report to release**. Third adapter bug root-caused in that codebase.

## Stack

**AI & Agents:** LangGraph · LangChain · Vercel AI SDK · multi-agent orchestration · LLM tool-calling
**Backend:** Node.js · NestJS · TypeScript · Effect-TS · PostgreSQL · Redis · microservices
**Frontend:** React 19 · Next.js · TypeScript
**Practices:** TDD (unit / E2E / evals) · API design · CI/CD · PII security · safety gates

## Contact

- Email: [dev.mahanfakhimi@gmail.com](mailto:dev.mahanfakhimi@gmail.com)
- Telegram: [@mahan_fk_dev](https://t.me/mahan_fk_dev)
- GitHub: [github.com/mahan-fk](https://github.com/mahan-fk)
- Case study: [nex-store technical case study (PDF)](https://github.com/mahan-fk/nex-store-architecture/blob/main/mahan-fakhimi-case-study.pdf)