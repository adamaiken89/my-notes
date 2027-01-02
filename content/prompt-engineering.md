# Prompt Engineering Skill — Idea Note

## Core idea

A prompting workflow for requirement-first thinking. Before proposing any solution, frame the requirement, generate
candidate ideas, compare them adversarially, and score how well the difference is understood.

## Why

Agents jump to solutions too early. Requirement framing + explicit difference scoring forces understanding first.

## Workflow

1. **Requirement framing**
   - Write the general task idea as a standalone statement.
   - Capture: goal, audience, constraints, success criteria, assumptions, unknowns.
   - No solution language.

2. **Idea matching**
   - Generate candidate task ideas that could satisfy the framed requirement.
   - Map each candidate to the requirement point by point.
   - Mark covered / partial / missing.

3. **Grilling comparison**
   - Invoke the existing `grilling` skill on each candidate vs the requirement.
   - Surface hidden assumptions, scope drift, ambiguity, unstated constraints.
   - Output a difference list per candidate.

4. **Score the difference (understanding, not solution quality)**
   - Rubric 0–4:

   | Score | Meaning |
   | --- | --- |
   | 0 | No framing; jumps straight to a solution |
   | 1 | Restates surface request; misses constraints and assumptions |
   | 2 | Goal + constraints captured; some assumptions explicit; gaps listed |
   | 3 | Clean separation of requirement vs candidate idea; gaps + open questions; no solution proposed |
   | 4 | Score 3 + falsifiable acceptance checks + confirmed with user; mismatch predictable |

   - Optional dimensions: constraint coverage, assumption surfacing, gap clarity, solution restraint.
   - Report score, evidence, confidence.

5. **Gate**
   - Stop after the difference report.
   - Do **not** propose a solution until the user confirms the understanding is correct.

## Famous skills to illustrate

- **Requirement framing**
  - Amazon Working Backwards PR/FAQ
  - RFC / ADR documents
  - User story + acceptance criteria
  - Jobs-to-be-Done
  - Shape Up pitch
  - Least-to-most prompting (solve easier sub-requirements first)
- **Idea matching**
  - Double Diamond (diverge then converge)
  - "How Might We" questions
  - Design Sprint Crazy 8s + dot voting
  - Prompt chaining (separate stages, don't stuff into one prompt)
- **Grilling comparison**
  - Socratic questioning
  - Red team / pre-mortem
  - Steelmanning
  - Five Whys
  - Existing `grilling` skill
- **Score understanding**
  - Feynman technique (explain back simply)
  - Analytic rubric scoring / LLM-as-a-judge
  - Gap analysis
  - Chain-of-Verification / self-critique (Reflexion)
- **Anti-premature-solution**
  - Design Thinking: understand before ideate
  - XY problem detection
  - Problem-first, solution-later

## Example

General idea: "Make onboarding docs better."

Candidate A: "Rewrite README."
Candidate B: "Add a getting-started tutorial."
Candidate C: "Interview new hires about confusion points first."

Grilling finds A/B assume docs are the real problem; C aligns better with an unstated diagnosis requirement. Score
understanding gap before picking anything. Stop and ask user.

## Next

- Draft the note into the repo if wanted (location/path TBD).
- Optionally turn it into an executable skill file later.
