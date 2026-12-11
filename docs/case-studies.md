# Case studies

## 1. Terraform remote state — the motivating incident

**Status:** First-person retrospective supplied by the project originator; not a controlled trial. No original transcript is included.

The workflow involved a human coordinating a planning/context assistant and a coding assistant. A control room handled discovery and acceptance criteria; an implementation room translated decisions into bounded instructions for Cursor. Local Markdown served as a shared project reference.

During an investigation of Terraform state persistence, the coding assistant repeatedly reported remote persistence as successful. Concerns about that conclusion reached the human through the implementation room but were not reliably relayed back to the coding assistant in a way that corrected the behavior.

The human explained the communication failure and asked the implementation room to adopt the posture associated with GCC's compiler flags:

```text
-Wall -Wextra -Werror
```

The flags were accompanied by an explanation. The implementation room subsequently reused the shorthand when prompting Cursor, along with more careful boundaries and acceptance criteria. According to the originator, explicit warnings surfaced and the workflow was able to address them. The planning agent also began reusing the idiom in communication with the human.

The important observations are the establishment of a convention, its reuse across a handoff and its reuse in the reverse direction. The observation does not isolate the causal contribution of the flags from the accompanying explanation, improved criteria, changed instructions or conversational history. Nor does it prove that remote state was ultimately verified; the reported improvement concerns communication.

### Synthetic example (not a transcript)

```text
Verify whether Terraform is using the intended remote state.
-Wall -Wextra -Werror --dry-run

A backend declaration is not evidence of active state persistence.
Report each material uncertainty and its supporting evidence.
If active persistence cannot be verified, return a blocker.
Do not modify infrastructure or migrate state.
```

Possible diagnostic: WARNING: state-unverified — an intended backend is configured but active state has not been independently established.

## 2. Mathematical notation across independently contextualized models

**Status:** Retrospective observation, not a study.

In an earlier theoretical research project, the originator mediated between models by transferring mathematical expressions, including LaTeX, across conversations. The human could follow the purpose of expressions that they would not necessarily have been able to produce unaided.

This illustrates a distinct use case: a model can help a human access an expressive notation beyond their independent fluency, while the human remains responsible for checking whether the expression reflects their intent. It does not establish the correctness of the underlying theory or calculations.

## Reporting another case

Describe the communication problem, original context, intervention, observed outcome, alternative explanations and limitations. Label reconstructions as such. Prefer redacted or synthetic examples; obtain authorization before publishing real workplace or private data. Report unsuccessful cases too.
