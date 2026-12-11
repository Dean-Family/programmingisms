# Programmingisms

**A shared vocabulary for humans and language models, borrowed from programming languages, mathematics and other engineered notations.**

> Use the language that best expresses the idea, even if the next sentence uses a different one.

We have spent generations developing precise ways to express computational ideas. A language model can interpret many of those notations alongside natural language, even when nothing is being compiled or executed.

Programmingisms documents how familiar technical expressions can be used to communicate intent outside their original execution environments.

## Start here

Read **[REFERENCE.md](REFERENCE.md)**. It is the entire portable reference. No installation, dependencies or framework required.

For an immediate example:

```text
Review this proposal -Wall -Wextra -Werror.
Flag material uncertainty, preserve the original scope and
do not report success until the relevant claims are verified.
```

The first time you introduce the shorthand, explain it. In later messages the shorthand can reinforce or stand in for that explanation. Use it in conversation, in instructions to an agent or when handing work from one model to another.

Other examples: `GOSUB` for a temporary conversational detour, `LEFT JOIN` to reconcile requirements with missing evidence and `with assume(...)` to temporarily explore a hypothesis.

## Use it

- Paste the reference into a chat or attach it as context.
- Vendor it into a project and explicitly direct agents to read it (for example, in AGENTS.md).
- Reference a pinned revision in an agent handoff, making sure the receiving agent can retrieve it.
- Borrow individual idioms without adopting the rest.

Models are encouraged to use the terminology when useful, explain it when needed and mix it with ordinary prose. Nothing here requires valid syntax or deterministic interpretation. A reference is not a permission system.

## Why this exists

Programmingisms began during a Terraform investigation in which two AI systems disagreed. The human explained the problem and introduced GNU compiler warning flags (`-Wall -Wextra -Werror`) as a shared operating convention. The agents began exchanging warnings, investigating discrepancies and communicating jointly endorsed findings.

What made the experience remarkable was what happened afterward: the agents continued using the convention in subsequent implementation work, where the originator found it highly useful. Later, introducing `--dry-run` before execution surfaced previously overlooked issues. These were ordinary technical expressions repurposed as a reusable vocabulary for communicating intent.

The original multi-agent setup was the setting of discovery, not a requirement. The same vocabulary can be used in an ordinary chatbot conversation, between agents or in any mixture of human and AI collaboration.

That anecdote motivates a broader question: can a shared repertoire of engineered expressions improve communication between humans and models, and in turn teach humans useful ways to think?

Read [the origin case](docs/case-studies.md), [the philosophy](docs/philosophy.md), [related literature](docs/literature.md) and [proposed experiments](docs/experiments.md) for the background. None is required to use the reference.

## Contribute

See [CONTRIBUTING.md](CONTRIBUTING.md). The goal is useful, transferable concepts, not a catalogue of technical slang.

**Status:** v0.1 draft. Interpretations are proposed conventions, not experimentally established guarantees. Licensing is pending maintainer selection.
