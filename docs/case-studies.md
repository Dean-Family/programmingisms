# Case studies

## 1. Terraform remote state — the motivating incident

**Status:** First-person retrospective supplied by the project originator; not a controlled trial. No original transcript is included.

The workflow involved a human coordinating three AI contexts: a Control Room responsible for discovery and direction, an Implementation Room responsible for translating that direction into actionable instructions and Cursor as the coding and execution agent. Local Markdown served as shared project context.

During an investigation of Terraform state persistence, Cursor reported that Terraform was reporting that it was persisting data remotely. The Implementation Room, however, believed Cursor's account had to be wrong. Thinking it was being helpful, the Implementation Room reported its disagreement to the human.

The human identified a different problem: the Implementation Room and Cursor were in disagreement, yet that disagreement was not being treated as a problem for the two agents to investigate together. The human explained this and established the following GNU compiler flags as their operating convention going forward:

```text
-Wall -Wextra -Werror
```

The flags were accompanied by an explanation of their intended meaning. The Implementation Room taught the convention to Cursor. Both then began reporting warnings to one another and investigating them, or returning to the human with recommendations for further investigation when necessary.

Once the relevant information became available, the Implementation Room communicated the investigation and its resulting position to the Control Room. Cursor co-signed the communications sent to the Control Room, and the Control Room agreed with the resulting assessment.

The important observation is not simply that more warnings appeared. A disagreement that had previously been reported to the human became an explicit subject of collaboration between the agents. The convention supported reciprocal diagnostics, investigation, escalation to the human when necessary and the communication of jointly endorsed findings to the Control Room.

Agreement is not itself proof of correctness. Here, the reported agreement followed investigation and the acquisition of relevant information; the original Terraform output, exact evidence and final technical conclusion are not reproduced in this account. The retrospective also cannot isolate the effects of the flags from the accompanying explanation, improved acceptance criteria, changed instructions or conversational history.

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
