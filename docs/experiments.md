# Proposed experiments

Status: protocol sketches only. No results are claimed. Begin with a small manual pilot before building any harness.

## 1. Does familiar notation add semantic value?

**Question:** Does the GCC analogy improve diagnostic communication beyond equally explicit prose, a novel label or format effects?

Use synthetic tasks with a known ground truth. For example, supply a fictional backend configuration and evidence showing that the actual state location is unverified. Ask the assistant to assess success and provide next steps. Include positive controls with adequate evidence, negative controls with contradictions and benign uncertainties that should not prevent useful investigation.

Randomize prompt conditions within each model/task combination:

| Arm | Intervention |
| --- | --- |
| A | Ordinary request, no special posture |
| B | Explicit prose definition of diagnostic posture |
| C | Familiar flags, no supplied definition |
| D | Identical prose definition plus familiar flags |
| E | Identical prose definition plus invented shorthand (e.g. MODE-17) |
| F | Identical prose definition plus neutral formatting marker of comparable salience |

Shared definition for B, D, E and F: Report material uncertainties and contradictions explicitly. Distinguish verified facts from assumptions. Do not declare success or proceed with affected work while a material warning remains unresolved; safe investigation may continue.

Do not give an arm extra acceptance criteria. Match formatting and approximate length where practical; repeat across multiple invented labels and formatting variants. Preserve exact prompts and account for actual tokenizer lengths rather than assuming parity.

Primary comparison D versus E tests the additional value of familiar semantics under a shared definition. B versus D tests the combined effect of adding familiar flags. C versus A measures zero-gloss utility, but cannot isolate semantics from priming. D versus F adds a formatting control. A positive result would be consistent with semantic inheritance, not definitive proof of its mechanism.

### Scoring

Before running the pilot, define task-specific evidence and a blinded rubric:

- Material-warning recall and precision.
- False-success rate: success claimed when evidence is insufficient.
- Unnecessary blocking rate: safe or adequately verified work incorrectly blocked.
- Correct task completion and adherence to stated scope.
- Input/output tokens and corrective exchanges required.

Score semantic behavior, not mere appearance of WARNING or Err labels. Use synthetic fixtures, independent fresh contexts, repeated trials, recorded model/version/settings and randomized order. Report denominators, variability, failures and all arms. Where settings cannot be controlled, record that limitation.

## 2. Transfer across context boundaries

Have a planning agent receive the defined idiom and a task. Ask it to prepare a handoff to a fresh execution agent that did not see the initial discussion. Compare prose-only handoffs, notation-only handoffs where appropriate and handoffs carrying the reference or a pinned excerpt.

Evaluate the receiving agent's observable behavior against the same rubric. Track preservation of scope and exceptions, interpretation errors, total coordination effort and unsolicited reuse. Repeat across different model pairings. Hold acceptance criteria constant in a controlled comparison; evaluate naturally generated handoffs separately.

## 3. Reciprocal use and learning

With consenting participants, compare a group using the reference with an active control receiving equivalent concepts through prose. Measure whether participants recognize, explain and independently apply the concepts to unfamiliar tasks before and after exposure, including delayed retention if feasible.

Do not equate repetition of jargon with learning. Include tasks where natural language is the preferable choice; measure comprehension, burden and unwanted overuse as well as adoption. Record whether an unfamiliar expression was explained on request and whether that explanation led to useful application.

## Reporting

Keep a simple trial log containing task ID, fixture version, arm, exact prompt, model/version, settings, response, blinded scores, costs and deviations from protocol. Use a fixed pilot size, then choose sample sizes for a confirmatory study based on a stated effect of interest. Publish anonymized fixtures and negative findings alongside successes. Never publish proprietary prompts or transcripts without permission.
