# Agentic Engineering Philosophy

Related: [AI 代理軟件工程 — 筆記](./agentic-software-engineering-lifecycle.md)

When coding agents can produce and change large amounts of code quickly, the
bottleneck moves from typing code to deciding **what to build, what constraints
to enforce, and how to judge the result**.

Two mainstream philosophies answer that question differently:

1. **Prototype-first, iterate continuously** — build something quickly, learn
   from running code and feedback, then refine.
2. **Refine the spec first** — make intent explicit before implementation so
   agents and humans work from a shared, checkable source of truth.

These are tendencies, not cults. Most experienced teams mix them. The useful
question is not "which camp is right?" but "how much upfront intent does this
change need, and what keeps the result honest?"

## Approach A: Prototype-first, iterate continuously

### Core belief

Requirements are uncertain. The fastest way to discover the right design is to
put a working artifact in front of users or engineers and let real feedback
reshape it. With agents, code becomes cheap enough to treat as a thinking
medium rather than a precious artifact.

The extreme version is **vibe coding**: prompt an agent, accept code that seems
to work, and iterate from observed behavior rather than reading the code
closely. The broader version includes disciplined engineers who use agents for
fast loops while still reviewing, testing, and maintaining the result.

### Practices

- Start with a thin prompt or sketch, generate an end-to-end slice, run it.
- Use short loops: change → run → observe → correct.
- Prefer working software and user feedback over long documents.
- Run agents in parallel on separate small tasks when the codebase allows it.
- Defer documentation until the design has stabilized.

### Supporters

- **Andrej Karpathy** coined *vibe coding* in February 2025, describing a style
  where you "fully give in to the vibes, embrace exponentials, and forget that
  the code even exists." The point was speed of exploration, not a claim that
  every production system should be maintained that way.
- **Addy Osmani** and co-authors of Google's *The New SDLC With Vibe Coding*
  argue that the lifecycle shifts from writing code to judging it, with agents
  driving fast implementation loops inside a harness of constraints, tools, and
  quality gates. This is an iteration-first view with engineering guardrails,
  closer to the middle ground than to careless prompting.
- **Kent Beck**'s *augmented coding* experiments emphasize rapid feedback,
  small steps, and tests as the safety net for AI-assisted development. Beck is
  not anti-specification; he is skeptical of big design up front and prefers
  executable checks and short cycles.

### Critics

- **Simon Willison** calls unchecked vibe coding the "fast, loose and
  irresponsible way of building software with AI—entirely prompt-driven, and
  with no attention paid to how the code actually works." Yet he also reports
  that agentic coding rewards tests, planning in advance, documentation, good
  version control, and code review. His objection is to abandoning
  accountability, not to fast iteration itself.
- **Birgitta Böckeler** (Thoughtworks) describes AI-assisted coding as a series
  of risk assessments: what is the probability the model is wrong, what is the
  impact, and would I detect it? She uses fast AI-assisted coding selectively
  and prefers small iterative steps, but does not treat speed as a substitute
  for verification.
- **Production and maintainability concerns**: reviewers cannot safely approve
  large generated diffs they do not understand; hidden assumptions, security
  holes, and accidental complexity accumulate faster than tests catch them.

### Pros

- Fastest way to discover unknown requirements and validate feasibility.
- Early feedback from real behavior beats speculative discussion.
- Low upfront cost; easy to throw away a bad direction.
- Agents are effective at scaffolding, probing APIs, and exploring design space.

### Cons

- Easy to mistake "it runs" for "it is correct".
- Large generated diffs hide design mistakes and make review superficial.
- Rework and architectural drift when the prototype quietly becomes production.
- Weak audit trail: why a decision was made disappears into chat history.
- Security, data handling, and performance may be ignored until late.

### Fails when

- The change is hard to reverse, regulated, security-sensitive, or touches many
  teams and contracts.
- There is no executable feedback (tests, types, benchmarks), so iteration
  cannot distinguish progress from plausible-looking regressions.

## Approach B: Refine the spec first

### Core belief

The scarce artifact is not code but **intent**. Agents fill gaps with plausible
assumptions, so making requirements, design constraints, and acceptance
criteria explicit before coding reduces ambiguity and gives both humans and
agents something to check against.

In its strongest form, the spec becomes the primary artifact: code is generated
from it and the human maintains the spec rather than the code.

### Practices

- Write requirements, design, and task breakdown before implementation.
- Use structured workflows such as requirements → design → tasks.
- Keep a project "constitution" or steering document for durable principles.
- Treat the spec as the source of truth; verify output against it.
- For the strongest form, generate code from specs and mark generated files as
  non-editable by hand.

### Supporters

- **Sean Grove** (OpenAI), in *The New Code*, argues that specs and clear
  communication are becoming the central engineering artifact—the "new code"—
  and that code is a lossy projection of intent that should be kept aligned
  with a well-written spec. The talk includes the argument that specs should
  beat code as the thing engineers carefully author and review.
- **GitHub Spec Kit** (introduced by Den Delimarsky and team) packages a
  spec-driven workflow around specify → plan → tasks → implement, with a
  project constitution and checklists. GitHub's framing is not "write once and
  forget": it asks developers to verify, reflect, and refine at each phase.
  Its aspiration is living specifications as a shared source of truth.
- **AWS Kiro** (Nikhil Swaminathan and Deepak Singh) explicitly positions
  specs as the bridge from prototype to production: prompt-only building gets
  a demo, but production requires documented assumptions, requirements, design,
  and traceability. Kiro generates requirements, design, and task artifacts for
  a feature before implementation.
- **Tessl** pursues the strongest version—spec-as-source—where specs are the
  primary artifact and code is generated to match them. Its framework marks
  generated code as derived from a spec rather than hand-edited.

### Critics

- **Birgitta Böckeler** finds the general principle of spec-first valuable, but
  is skeptical of heavy implementations. In her evaluation of Kiro, Spec Kit,
  and Tessl, she reports that the workflows felt like overkill for small changes,
  produced piles of repetitive Markdown to review, and gave a false sense of
  control when agents ignored parts of the spec. She writes: "I'm very skeptical
  that lots of up-front spec design is a good idea, especially when it's overly
  verbose."
- **Spec-as-source resembles model-driven development (MDD)**: Böckeler notes
  that MDD struggled to take off for business applications because of awkward
  abstraction levels and overhead. LLMs remove some of the generator burden but
  introduce non-determinism; spec-as-source risks inheriting both inflexibility
  and non-determinism.
- **Agile and XP lineage**: Kent Beck, Martin Fowler, and other Agile Manifesto
  signatories famously value "working software over comprehensive
  documentation", small iterative steps, and executable specifications such as
  tests. This tradition opposes big upfront specs, not all written intent. It
  also predates LLMs; agents make the trade-off sharper, not different in kind.
- **Specs rot**: a document written before the code can become stale after the
  first real feedback. Maintaining two sources of truth (spec and code) adds
  cost and can create disagreement about which one is authoritative.

### Pros

- Shared intent before implementation; fewer silent assumptions.
- Better agent context and more coherent multi-file output.
- Traceability from requirement to implementation and test.
- Strong fit for complex interfaces, cross-team contracts, compliance, and
  architecture with high blast radius.
- Reviewing intent can be cheaper than reviewing a huge generated diff.

### Cons

- Slower feedback; requirements are often discovered by building.
- Verbose specs create review overload and become another maintenance burden.
- False confidence: an agent may follow the letter of a spec while missing the
  point, or ignore parts of it.
- Heavy upfront process can crowd out small iterative steps, which are the
  best-known way to stay in control.
- Spec-as-source adds tooling and abstraction risk, especially for brownfield
  codebases.

### Fails when

- The problem is novel or poorly understood, so the spec encodes guesses.
- The workflow is applied uniformly to tiny bug fixes and large features alike.
- The team treats writing the spec as the finish line instead of verifying the
  running system.

## Comparison

| Dimension             | Prototype-first, iterate                 | Refine spec first                                |
| --------------------- | ---------------------------------------- | ------------------------------------------------ |
| Primary artifact      | Working code and observed behavior       | Written intent: requirements, design, acceptance |
| Learning style        | Build to discover                        | Think to narrow before building                  |
| Feedback speed        | Fast                                     | Slow initially                                   |
| Best for              | Uncertain requirements, exploration      | High-risk, complex, multi-team, compliance       |
| Main risk             | Uncontrolled complexity and weak review  | Stale, verbose specs and false confidence        |
| Control mechanism     | Tests, feedback, reversibility           | Spec review, traceability, verification          |
| Agent role            | Generator in a tight loop                | Implementer of an explicit contract              |

## Middle ground

The debate is often false precision: the useful choice is **how much and what
kind of intent to externalize before acting**.

### 1. Spec-anchored, not spec-as-source

Böckeler's distinction is the clearest map:

- **Spec-first**: write a spec before the task, then let it go.
- **Spec-anchored**: keep the spec alive while the feature evolves, using it
  for maintenance and future changes.
- **Spec-as-source**: edit only the spec; code is generated and not hand-edited.

The middle path is **spec-anchored with code still editable**: write a short,
durable intent note and acceptance criteria, keep it near the feature, and
update it when reality teaches something. Avoid turning every change into a
multi-file ceremony.

### 2. Thin spec + executable contract

Write only the intent that cannot be inferred from the code: goal, constraints,
non-goals, edge cases, and acceptance examples. Turn acceptance criteria into
tests, type contracts, schemas, or BDD-style examples. Those checks become the
living, executable part of the spec and fail when implementation drifts.

This combines the Agile/XP instinct with specification discipline: prose holds
the *why*, executable checks hold the *what*.

### 3. Plan, slice, implement, re-plan

Use an explicit planning step before editing, then implement in small vertical
slices, verify each slice, and revise the plan. Agents work well inside this
loop because the plan limits scope and tests provide fast feedback. Treat the
plan as a working hypothesis, not a contract written in stone.

### 4. Choose rigor by blast radius

| Situation                                                       | Default bias                                         |
| --------------------------------------------------------------- | ---------------------------------------------------- |
| Throwaway prototype, spike, UI exploration                      | Prototype-first                                      |
| Small reversible change behind tests and feature flags          | Thin spec + iterate                                  |
| Cross-team API, schema or migration with many consumers         | Spec-first                                           |
| Auth, payments, safety, privacy, regulated behavior             | Detailed spec + independent verification             |
| Unclear product problem                                         | Prototype to learn, then specify the stabilized core |
| Stable, well-understood interface with high cost of being wrong | Spec-first, verify against executable checks         |

### 5. Keep only durable artifacts

Prefer artifacts that remain useful after the chat ends:

- A short feature brief: problem, constraints, non-goals, success measures.
- Acceptance tests and examples.
- Architecture decision records (ADRs) for irreversible or surprising choices.
- API/schema contracts and migration plans when other teams depend on them.
- Updated README or runbook sections when operational behavior changes.

Avoid giant generated design documents nobody rereads. If a document cannot
change a decision or verify a result, delete it.

### 6. Make verification independent of the author

Whether the work started from a prompt or a spec, the same question remains:
what evidence shows this is correct? Useful controls include tests written or
reviewed independently of the implementation, type checking, linting, security
scanning, benchmarks, staged rollout, and focused human review of the riskiest
parts. Agents can produce plausible code and plausible specs; plausibility is
not evidence.

## A practical stance

For most product engineering in the agentic era, neither pure camp is a good
default. A resilient default is:

1. **Start with the smallest explicit intent** that makes success testable:
   goal, constraints, non-goals, and a few acceptance examples.
2. **Prototype the uncertain parts** instead of specifying guesses in detail.
3. **Turn stable decisions into executable checks**—tests, contract schemas,
   type boundaries—and keep a short living note for the why.
4. **Scale rigor with blast radius**: more specification, independent
   verification, and human sign-off where mistakes are costly or hard to
   reverse.
5. **Keep the human accountable** for intent, trade-offs, and the final result.

The philosophy underneath: agents accelerate execution, so the quality of
**intent, constraints, and feedback loops** matters more than ever. Spec-first
and prototype-first are both tools for improving those loops. Choosing the
right loop for the risk at hand is the engineering judgment.

## References

- Andrej Karpathy, original "vibe coding" post:
  <https://x.com/karpathy/status/1886192184808149383>
- Simon Willison, *Vibe engineering* (7 October 2025):
  <https://simonwillison.net/2025/Oct/7/vibe-engineering/>
- Birgitta Böckeler, *Understanding Spec-Driven-Development: Kiro, spec-kit, and
  Tessl* (15 October 2025):
  <https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html>
- Birgitta Böckeler, *To vibe or not to vibe* (23 September 2025):
  <https://martinfowler.com/articles/exploring-gen-ai/to-vibe-or-not-vibe.html>
- Sean Grove, *The New Code* (OpenAI, AI Engineer):
  <https://www.youtube.com/watch?v=8rABwKRsec4>
- GitHub Blog, Den Delimarsky, *Spec-driven development with AI*:
  <https://github.blog/ai-and-ml/generative-ai/spec-driven-development-with-ai-get-started-with-a-new-open-source-toolkit/>
- AWS Kiro, *Introducing Kiro* (Nikhil Swaminathan, Deepak Singh, July 2025):
  <https://kiro.dev/blog/introducing-kiro/>
- Tessl, spec-driven development:
  <https://tessl.io/>
- Addy Osmani, *The New Software Lifecycle* (June 2026):
  <https://addyosmani.com/blog/new-sdlc-vibe-coding/>
- Addy Osmani, *Agentic Code Quality* (August 2026):
  <https://addyosmani.com/blog/agentic-code-quality/>
- Agile Manifesto:
  <https://agilemanifesto.org/>
