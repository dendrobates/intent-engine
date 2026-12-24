# Prior Art Notes

Searched 2026-09-18. Nothing existing does what the charter describes. The pieces it composes all exist.

| Project | What it does | Where it stops | Relationship |
| --- | --- | --- | --- |
| AGENTS.md (Agentic AI Foundation, Linux Foundation) | Markdown instruction file read by coding agents | Prose, no schema, no enforcement | Consumer. The agent loader emits the coding projection into it. |
| GitHub Spec Kit, Kiro, Tessl | Spec-driven development: feature specs, constitutions, steering files, organization usage specs | Per repository, prose or per-feature, enforced only through generated tests, no targets, no profiles | Adjacent. Vendors in this space state that governance across an organization is the unsolved problem. |
| Regenerative software (Chad Fowler, The Phoenix Architecture) | Systems built to be regenerated: specification, evaluations, context boundaries and provenance outlive the code | One system and its team; evaluations are executable; names no owner for constraints that cross systems | Adjacent, at the system level. Source of the regeneration test and of evidence that expires. A system's behavioral specification sits beside the intent file, not inside it. |
| Policy Cards (arXiv, October 2025) | Machine-readable runtime governance for AI agents: allow/deny rules, obligations, evidence, crosswalks to NIST AI RMF and the EU AI Act | Governs the agent at runtime, not the system the agent builds | Adjacent. Read before naming obligation and evidence fields. |
| OSCAL (NIST) | Catalogs, profiles, system security plans; 2026 extensions add enforcement modes (block, warn, monitor) for AI compliance evidence | Compliance controls only; no developer-facing projection | Consumed. Profiles should import OSCAL profiles. Enforcement tags should not reinvent OSCAL's. |
| Open Application Model, Score | Separate a workload's intent from platform configuration | No obligations, data classification, or regulation | Adjacent, platform side. |
| Kratix | Builds internal platforms from "Promises" | Platform capability, not intent | Name collision on "Promise." |
| Oracle Open Agent Specification | Declares agent graphs and workflows | Different problem | Name collision on "Agent Spec." |
| Intent Engineering Framework (Huryn) | Methodology for configuring agents: strategy, constraints, autonomy boundaries, stop rules | Not a format, not machine-readable, not enforced | Adjacent vocabulary. |
| ATIF v2.0 (Harbor; added 2026-12-19) | Open format for the record of an agent session: prompts, model replies, tool calls, tool results | Records what an agent did. States nothing about what the system must be. No obligations, targets or profiles | Adjacent, evidence side. Not consumed in version one. A later consumer could attach a trajectory as provenance for generated code. |

## Sources

- https://dev.to/krlz/spec-driven-development-in-2026-what-it-is-the-tooling-and-how-teams-actually-use-it-2fk2
- https://tessl.io/blog/tessl-launches-spec-driven-framework-and-registry
- https://www.truefoundry.com/blog/spec-driven-development-ai-agents
- https://chadfowler.com/regenerative-software/
- https://arxiv.org/abs/2510.24383
- https://arxiv.org/html/2604.13767v1
- https://zylos.ai/research/2026-04-22-declarative-agent-specification-configuration-languages/
- https://docs.kratix.io/workshop/writing-a-promise/kratix-and-promises
- https://www.productcompass.pm/p/intent-engineering-framework-for-ai-agents
- https://pages.nist.gov/OSCAL/
- https://agents.md
- https://opensource.googleblog.com/2026/12/one-open-format-for-ai-agent-trajectories-why-were-building-atif-v2-0-with-harbor.html
