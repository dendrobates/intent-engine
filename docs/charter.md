# Intent Language Project Charter

Draft 2026-09-18 · Rick

## Summary

This project defines an open, non-executable language for declaring what a system is and what must hold true about it, so that an AI agent can honor that intent while writing code and a delivery pipeline can verify that the intent was honored before the code ships. It captures, in one versioned file, every judgment a human would otherwise have to make and remake: what the system is for, who it serves, what data it handles, what must hold for availability, cost, observability, compatibility, security, and regulation, and the organization's own standards. Regulatory compliance is one profile among many, not the sole purpose. The two consumers read different projections of that one file: the coding agent gets what the system is and what it must not decide, the pipeline gets everything that depends on where and under what rules the system is deployed. It says what, never how. Whether an obligation is met in application code or by the platform is the consumer's decision, not the file's.

The language serves two modes at once. Today, humans write most code and the file is the contract that code is checked against. Tomorrow, agents generate most code and the file is the source the code is generated from. The same file, unchanged, serves both. This project is the tool for making that transition.

The project is neutral. The specification and its reference implementations are governed independently of whoever funds or builds on them.

## The problem

Intent lives in two places today and they do not talk to each other.

Agent instruction files (AGENTS.md, CLAUDE.md, .cursorrules) are prose. The agent reads them before it writes code. Nobody can enforce them, diff them meaningfully, or prove in a pipeline that they were followed. Policy engines (OPA, Kyverno, Sentinel, Conftest) are the opposite. They are enforceable in CI and carry no reason, no priority order, and nothing an agent can reason from when two rules conflict. They also describe the how: a specific resource shape, a specific configuration value.

No format exists that the agent consumes before it writes the code and the pipeline verifies after. No format lets a product owner say "this is a customer-facing commerce application that handles PII" and have that sentence carry consequences in both places. That is the gap.

The gap gets worse, not better, as agents write more of the code. When production becomes non-deterministic, the code stops being the thing that binds the system. Something has to. If it is not a declared, versioned, checkable statement of intent, it is nothing.

## Prior art

Nothing existing does what this charter describes. Several projects sit next to it.

| Project | What it does | Where it stops | Relationship |
| --- | --- | --- | --- |
| [AGENTS.md](https://agents.md) (Agentic AI Foundation, Linux Foundation) | Markdown instruction file read by coding agents | Prose, no schema, no enforcement | Consumer. The agent loader emits the coding projection into it. |
| [GitHub Spec Kit](https://github.com/github/spec-kit), [Kiro](https://kiro.dev), [Tessl](https://tessl.io) | Spec-driven development: feature specs, constitutions, steering files, organization usage specs | Per repository, prose or per-feature, enforced only through generated tests, no targets, no profiles | Adjacent. Vendors in this space state that governance across an organization is the unsolved problem. |
| [Policy Cards](https://arxiv.org/abs/2510.24383) (arXiv, 2025) | Machine-readable runtime governance for AI agents: allow/deny rules, obligations, evidence, crosswalks to NIST AI RMF and the EU AI Act | Governs the agent at runtime, not the system the agent builds; no code or pipeline binding | Adjacent. Read before naming obligation and evidence fields. |
| [OSCAL](https://pages.nist.gov/OSCAL/) (NIST) | Catalogs, profiles, and system security plans for compliance controls; 2026 extensions add enforcement modes for AI compliance evidence | Compliance controls only; no developer-facing projection | Consumed. Profiles should be able to import an OSCAL profile. Enforcement tags should not reinvent OSCAL's. |
| Open Application Model, [Score](https://score.dev) | Separate a workload's intent from platform configuration | No obligations, data classification, or regulation | Adjacent on the platform side. |
| [Kratix](https://kratix.io) | Builds internal platforms from "Promises" | Platform capability, not intent | Name collision. Kratix owns "Promise" in this space; the charter uses the word only as lineage. |
| Oracle Open Agent Specification | Declares agent graphs and workflows | Different problem | Name collision. Avoid "Agent Spec" or anything near it. |

The specific combination here does not exist anywhere: one non-executable file, two projections, targets and profiles carrying region and regulation, prohibitions derived from the profile catalog. The pieces it composes all do.

## The language

Programming languages were never for the machine. The machine runs bytes. Languages exist so a human could state a promise precisely enough that a compiler could check it, and the syntax was the price of that precision. AI removes the human's need to pay the price in syntax. It does not remove the need for the promise to be checkable.

So this is not a lower-friction programming language. It is a language of promises. The precision moves out of the syntax and into the semantics: exact about what must hold, silent about how. It must be formal enough to diff, version, lint, and gate in CI. It must be plain enough that a product owner can write "customer-facing, handles PII, must satisfy EU residency" without an engineer in the room.

The language has three ancestors.

- Design by contract (Meyer, Eiffel): preconditions, postconditions, and invariants as first-class statements about a system, separate from its implementation.
- Datalog: facts plus rules yield derived conclusions. The intent model below has exactly that shape.
- Promise Theory (Burgess, CFEngine): an agent declares what it promises, and a promise is kept or not kept. Attestation in this project is a promise kept.

One design rule follows from all of it and it is not negotiable. The language is not executable. It is a declarative domain-specific language. No control flow, no conditionals, no iteration, no functions, no templating, no escape hatch to code. The moment it can express how, people will use it to express how, and it collapses back into a programming language with worse tooling. Declarative only. Datalog-shaped, not Python-shaped.

The pressure to add logic will come, from contributors with real use cases, and the answer is the same every time. If a statement needs logic to be true, the logic belongs in a profile or a satisfier, not in the language. A profile can compute what an obligation means for a target. A satisfier can compute whether a requirement is met. The intent file only ever states facts and obligations, and a valid intent file resolves to the same obligations every time it is read.

The consequence for existing languages is not that they change. They move down a level. Code becomes what assembly is today: generated, regenerated, rarely read, never the source of truth. The intent file becomes the source of truth. The code becomes a build artifact.

## Two modes, one file

The project supports both the world that exists and the world that is coming, and it is the tool for moving from one to the other.

In the first mode, humans write the code, with or without an agent assisting. The intent file is a contract. The agent reads it so its suggestions honor it. The pipeline reads it so nothing that violates it gets merged. Nothing about how the team works has to change on day one. A team adopts the file, gets a gate in CI, and gets an agent that knows what the system is supposed to be.

In the second mode, agents generate the code. The intent file is the source. The agent reads it and produces an implementation that satisfies every obligation, choosing between application code and platform capability as the profile and the satisfiers allow. The pipeline reads the same file and verifies the result. Humans review intent, not code.

The file does not change between modes. A team can be in the first mode for one service and the second mode for another, against the same organizational intent, and neither the file nor the gate knows the difference. That is what makes it a transition tool rather than a bet on one future.

The design constraint this imposes: nothing in the language may assume an agent wrote the code, and nothing may assume a human did. Every obligation has to be checkable against code regardless of who or what produced it. And in both modes the split is the same: the coder, human or agent, sees only the coding projection, and the pipeline owns everything that depends on the deployment target.

## What counts as intent

Intent is every decision a human would otherwise make by hand, at design time, at review, or at three in the morning, that can be stated in advance as a fact or an obligation. Regulation is one source of those decisions and the easiest to explain. It is not the scope.

The first version enumerates these categories in the core vocabulary. Each is a namespace of facts and obligations, and each is extensible.

| Category | Facts | Obligations (examples) |
| --- | --- | --- |
| Purpose | what the system is for, who it serves, exposure | customer-facing, internal only, partner-facing |
| Data | classes handled, ownership, source of truth | stored correctly, retained correctly, never leaves the system |
| Availability and recovery | business tier | recovery time and data loss tolerance by tier, not by platform default |
| Observability | what production must be able to answer | every request traceable, every customer-visible failure explained |
| Cost | the business unit cost is measured in | cost per order, per claim, per customer, within a bound |
| Compatibility | public interfaces, consumers | no breaking change without a version, deprecations announced |
| Security | trust boundaries, identity sources | least privilege, secrets never in code, authenticated at the boundary |
| Regulation | jurisdictions the organization may operate in | residency, retention, consent, audit, as the profiles expand them |
| Organizational standards | approved platforms, languages, patterns | use the platform data store, use the golden path for services |
| Operations | ownership, on-call, change windows | every service has an owner, every change is reversible |

A category not in the list is added as a namespace, by the organization or by a contributed profile, without a change to the core. The core stays small. The catalog grows.

## Configurable and extensible

Every part of the model is open to extension in the same way. Facts and obligations are namespaced: core terms ship with the specification, and an organization adds its own under its own namespace with no change to the core. Profiles are files, so an organization writes its own alongside the contributed ones, and an internal engineering standard is a profile exactly as a regulation is. Satisfiers are published by whoever runs a capability, so a platform team, a vendor, or a single repository can declare one. Enforcement tags are a small closed set in version one and a stated extension point after. Targets are declared per organization. Nothing in the model is fixed except the rule that none of it is executable.

The consequence: two organizations using the same specification will have different vocabularies, different profiles, and different satisfiers, and the same consumers will read both. That is the design, not a gap. The specification defines the shapes and the resolution rules. The organization supplies the judgment.

## The model

The language has seven parts. Take the example "this is a customer-facing ecommerce app and PII must be stored correctly" and all seven fall out of it.

| Part | What it is | From the example |
| --- | --- | --- |
| Facts | Declarations about the system: what it is, who it faces, what data it handles, what tier it runs at. Stated, not derived. | exposure: public; users: customers; domain: commerce; data: PII; availability: tier-2 |
| Obligations | What must hold true, stated in business terms, with the resolution left open on purpose. Any category above. | PII is stored correctly; checkout stays available; cost per order stays within bound |
| Profiles | Versioned, separately maintained mappings that expand an obligation, given the facts and the target, into concrete requirements. Where enumerated judgment lives: regulation, the organization's standards, a domain's conventions, an operating tier. | EU profile expands "stored correctly" to residency, encryption at rest, retention limits; tier-2 profile expands "stays available" to a recovery time and a data loss bound |
| Deployment targets | Declarations of where the system runs: a name, a region, the profiles that apply there. A default target exists from the first commit so the pipeline runs before any placement decision is made. | target: default (organization baseline); later target: eu-prod; region: EU; profiles: EU data protection |
| Satisfiers | Declarations by a platform or a codebase that a requirement is met, with evidence. | Platform attests "encrypted at rest for PII" via its managed data store |
| Projections | The two readings of one file: the coding projection (facts, prohibitions, abstractions to use) and the pipeline projection (resolved requirements per target). | Coder: do not fix the region. Pipeline: bind the data store to the EU region |
| Precedence | The rule for combining layers: organization, domain, repository, task. | Org declares PII handling; the app cannot weaken it |

The intent file holds facts and obligations and nothing else. It never names a technology. "Use KMS" does not appear in it. The platform says "I satisfy encryption at rest for PII," the profile says that requirement follows from the facts, and the gate checks the two against each other. Attestation is what keeps the how out of the file.

Region and regulation are facts about the deployment target, not about the app. The app's intent file never names a region. Every organization has a default target from the first commit: no region, the organization's baseline profiles, and every satisfier the platform provides everywhere. The pipeline resolves against the default target on day one, so a project builds and verifies before anyone has decided where it will run. A concrete target adds region and profiles on top of the baseline. Declaring one resolves the same intent file against the added profiles, binds the satisfiers for that region, and verifies the code against them. When a regulation changes, the profile changes and every intent file under it is unaffected.

The coding projection is derived, not written. Everything the pipeline decides per target is something the coder is told not to decide in code. The prohibitions come from the organization's full catalog of profiles, every region and regulation the organization could ever deploy to, not from the targets that exist today. If the prohibitions came from today's targets, a US-only app would be free to fix a US region and the EU deployment would fail six months later.

Worked through: the app ships to a US target. The coder was told to use the platform data store for PII, not to fix a region, not to choose an encryption method, not to set retention. Six months later someone declares an EU target. The pipeline resolves the same intent file against the EU profile, binds the platform data store to the EU region with encryption and a retention limit, and verifies the existing code. The code passes because it decided none of those things. No code change. If the code had fixed a US region anywhere, the build for the EU target fails and the report names the obligation.

Precedence is two rules and both fit in one sentence. Facts compose downward: an organizational fact applies to every system beneath it. Obligations only accumulate: a lower layer can add one and can never weaken one.

Each obligation carries an enforcement tag that tells consumers how it gets checked: a hard gate, a model-judged rubric, or advisory. Without the tag, CI cannot honor it and the agent cannot tell what is negotiable.

The vocabulary of facts and obligations (PII, payment data, customer-facing, internal) is the hard part. It has to be small, namespaced, and extensible, or every profile gets rewritten per organization. Deciding what goes in the core is the first governance decision the project makes, and it is made in this charter, not in a pull request.

## What the files look like

Syntax is undecided. The shapes below are the model written out, not a proposal for the serialization. Four files, written by four different people, and two projections that are derived from them and never written by hand.

The app's intent file. Written by the product owner. It names no region, no technology, no regulation.

```
system: storefront
facts:
  exposure: public
  users: customers
  domain: commerce
  data: [pii, payment]
  availability: tier-2
  cost-unit: order
obligations:
  - pii.stored-correctly          enforce: gate
  - payment.handled-correctly     enforce: gate
  - checkout.available            enforce: gate
  - cost.per-unit within bound    enforce: advisory
  - api.no-breaking-change        enforce: gate
  - requests.traceable            enforce: gate
```

Deployment targets. The default target exists before any placement decision and is what the pipeline resolves against from the first commit. A concrete target, written by whoever owns the environment, adds a region and profiles on top of it.

```
target: default
profiles:
  - org/engineering-standards @ 4
  - org/tier-2-operations @ 1
  - core/pii @ 1

target: eu-prod
extends: default
region: eu
profiles:
  - eu/data-protection @ 2
```

A profile. Written and versioned by compliance, or imported from an OSCAL profile. It expands an obligation into requirements given the facts and the target. A profile matches on facts; it does not compute.

```
profile: eu/data-protection
version: 2
expands:
  pii.stored-correctly:
    requires:
      - pii.residency: in-region
      - pii.encrypted-at-rest
      - pii.retention: at-most 30d
      - pii.access-logged
```

A satisfier. Published by the platform team for a capability they run. Evidence is what the pipeline checks; the file never says how the capability is built.

```
satisfier: platform/datastore
provides:
  - pii.encrypted-at-rest
  - pii.residency: in-region      regions: [us, eu]
  - pii.retention: configurable
  - pii.access-logged
evidence: attestation signed by platform team, per region
```

The coding projection. Derived by the agent loader from the intent file and the organization's whole profile catalog, then handed to the coding agent. It is the same for every target because it is built from every profile the organization could ever apply.

```
system: storefront (public, customers, commerce; handles pii and payment)
use: platform/datastore for any data tagged pii
use: platform/payments for any data tagged payment
do not decide: region, residency, encryption method, retention period, access logging
do not embed: regional endpoints, key material, retention values
```

The pipeline projection for one target. Derived by the pipeline agents when eu-prod is declared. This is also the shape of the report a human reads when the build fails.

```
target: eu-prod
pii.stored-correctly  (gate)
  pii.residency in-region   satisfied by platform/datastore @ eu   attested
  pii.encrypted-at-rest     satisfied by platform/datastore        attested
  pii.retention at-most 30d satisfied by platform/datastore        attested
  pii.access-logged         satisfied by platform/datastore        attested
  code decides none of the above                                   verified by scan
result: pass
```

If the code had fixed a US region anywhere, the last line reads "code fixes region: us-east-1 in config/db.py" and the result is fail, with the obligation named.

## Who writes what

| File | Written by | Changes when |
| --- | --- | --- |
| Intent file | Product owner, with the team | The system's purpose or data changes |
| Deployment target | Whoever owns the environment | The system goes somewhere new |
| Profile | Compliance or security, versioned; or imported from OSCAL | A regulation or an internal standard changes |
| Satisfier | The platform team, per capability | The platform gains or loses a capability |
| Coding projection | Nobody. Derived. | Any of the above changes |
| Pipeline projection | Nobody. Derived per target. | Any of the above changes |

No one person has to understand all four files. The product owner never reads a profile. The compliance team never reads code. The platform team never reads an intent file. Each writes the thing they already own, and the two projections are where they meet.

## Consumers

Version one ships a schema and exactly two reference consumers, one per projection. A spec with no consumers dies. A tool with no spec becomes a product.

The agent loader reads the intent file and the organization's profile catalog and presents the coding projection to a coding agent before it writes anything: what the system is, what it must not decide, which platform abstractions to use. It never presents a regulation. It is the bridge from this language to the instruction files agents already read, so adoption does not require replacing anyone's tooling. In the first mode it shapes suggestions. In the second mode it is the input.

The pipeline agents read the same file, the declared targets, and the profiles those targets name. For each target they resolve the obligations into concrete requirements, bind the satisfiers the platform provides for that region, and verify the codebase against what remains. They run as ordinary pipeline steps and produce a report a human can read: which target, which obligations, which satisfiers, which gaps. They run against the default target from the first commit, and a new target declaration runs them again with that target's profiles added.

Both consumers read one source. The coding projection is derived from the same profile catalog the pipeline resolves against, so the two can never drift apart by construction. If they ever disagree on what an intent file means, that is a bug in the spec, not in a consumer. The project keeps a conformance suite for exactly that reason.

## Out of scope for version one

- Any executable construct in the language: control flow, functions, templating, embedded code.
- Enforcement engines. The gate calls existing tools (policy engines, scanners, test suites) as satisfiers. It does not replace them.
- Runtime enforcement. Version one binds at authoring time and at merge time. Production-time checks are a later consumer.
- More than one written profile. Version one ships one profile, most likely PII handling for a public-facing application, as proof that the profile layer works. Regional and regulatory profiles follow.
- A hosted service, a UI, or a marketplace of profiles.
- Migration of existing policy-as-code into the language.

## Governance

The project is neutral from the first commit. The specification, the reference consumers, and the reference profiles are governed independently of any single company, funder, or publication, whoever pays for the work around them. The Four Opens apply in full: open source, open design, open development, open community.

Governance is written before the schema is. A contribution process, a decision process for changes to the core vocabulary, and a published rule for how profiles are accepted all exist in the repository on day one. Changes to the core vocabulary require more than one maintainer and a public comment window. Profiles are contributed under a lighter process, because a profile that is wrong harms only the organizations that adopt it, and a core term that is wrong harms every profile.

The project needs a second maintainer who does not share an employer with the first, before the first public release.

The first two recruits are the people who own the two halves the project joins. One from the agent tooling side, where the instruction file conventions live. One from the policy side, where OPA and Kyverno live. If both see their own problem in the spec, it is a standard. If only one does, it is a plugin for the other.

## Open questions

- [ ] Name. Undecided; intent-engine is the placeholder. Known collisions to check against before choosing: Tenet, Covenant, Mandate, Invariant, Operator, Construct, Agent Spec, Promise.
- [ ] Core vocabulary. Which facts and obligations ship in the core namespace for version one, and which are left to profiles and organizational extensions.
- [ ] Serialization. YAML for adoption, or a purpose-built syntax for precision. The non-executable rule is easier to hold with a purpose-built syntax and harder to adopt.
- [ ] Attestation format. How a platform declares a satisfier, how a codebase declares one, and what counts as evidence for each enforcement tag.
- [ ] First profile. Which single profile ships with version one as proof of the layer.
- [ ] Enforcement tags. The exact set, and whether a model-judged rubric belongs in version one or waits.
