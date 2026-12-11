# Programmingisms — semantic reference

Version: 0.1 draft

A programmingism is an expression borrowed from an established technical language or convention and used to communicate intent beyond its original execution environment.

## Using this reference

Use natural language, technical notation or any mixture of the two. Choose the expression that makes the intended meaning easiest to communicate. This reference supplies default interpretations; it does not replace native semantics, require executable syntax or define a new grammar.

- Interpret idioms according to their surrounding context. An explicit local definition takes precedence over a default here.
- Distinguish a figurative directive from actual code, a tool command, a quotation or an example. Ask or flag ambiguity if the distinction materially affects the work.
- Humans and models may introduce and reuse these idioms, including when communicating across independent contexts. Explain unfamiliar notation when asked or when comprehension matters; avoid gratuitous jargon.
- When delegating, preserve applicable intent, scope and exceptions. Include a gloss when a recipient may not share the convention.
- These expressions neither confer permissions nor guarantee behavior. Actual actions remain subject to the relevant authorization, tools and safeguards. Do not imply execution, verification or durable memory unless established.

The examples below are communicative illustrations, not necessarily valid programs. Every entry is optional.

## 1. Compiler diagnostics

**Origin:** GCC and related compiler conventions.

**Native meaning:** `-Wall` enables a selected collection of warnings; `-Wextra` enables additional warnings; `-Werror` promotes enabled warnings to errors.

**Interpretation:** Surface material problems, uncertainty and inconsistencies rather than smoothing them over. Extra warnings include secondary concerns. Under `-Werror`, unresolved material warnings prevent a declaration of success or progression of affected work. Investigation can continue.

```text
Review the migration -Wall -Wextra -Werror.
WARNING: state-unverified — backend declaration is not proof of remote persistence.
```

Use stable, descriptive warning IDs where useful. `-Wno-error=state-unverified` permits an acknowledged warning to remain nonblocking; it does not resolve it. `-Wno-state-unverified` would suppress that diagnostic under the adapted convention. Prefer explicit acknowledgment to suppression. Local scope and materiality matter; do not invent concerns simply to populate a warning list. `-Wpedantic` requests close adherence to the stated specification or standard, not arbitrary obstruction.

## 2. Command-line modifiers

**Origin:** Common CLI conventions (not universal across utilities).

**Native meaning:** Many tools offer dry-run, quiet and verbose modes; exact flags and effects are tool-specific.

**Interpretation:** `--dry-run` requests planning, inspection or a preview without applying changes. `-q` requests concise output; `-v`, `-vv`, `-vvv` request progressively more supporting detail. `-O0`, borrowed from compiler optimization controls, may express a preference for straightforward, inspectable implementations over clever optimizations.

```text
Plan the migration --dry-run -vvv.
Report the decision -q, but retain material warnings.
```

A conversational dry run does not make an actual command safe. Verbosity refers to accessible evidence and explanations, not hidden internal reasoning. None of these flags automatically overrides another instruction.

## 3. S-expressions

**Origin:** Lisp and its family of languages.

**Native meaning:** Nested symbolic expressions represent data and, under appropriate evaluation rules, executable forms.

**Interpretation:** Use nesting to express grouping, relationships, scope and procedural composition. English may appear anywhere it improves clarity.

```lisp
(review manuscript
  (preserve authorial-voice)
  (check
    (claims against primary-sources)
    (chronology against known-dates))
  (if (unsupported? claim)
    (flag claim)
    (retain claim)))
```

The forms need not exist in any Lisp implementation. Nesting communicates structure, but evaluation order, quantification and exceptional behavior should be made explicit when consequential.

## 4. Mathematical notation

**Origin:** Mathematics; LaTeX is a common way to represent it in text.

**Native meaning:** Quantifiers, logical connectives, functions, sets and equations express formal relationships.

**Interpretation:** Use notation for relationships, invariants, constraints and optimization objectives. Define symbols and domains sufficiently for the intended audience.

```text
For every supported input x, preserve f_old(x) = f_new(x).
Minimize latency subject to cost <= budget.
```

A formal-looking statement is not necessarily true or measurable. Do not mistake an assumed invariant for a proven one, or a model for the phenomenon it represents.

## 5. References, mutation and results

**Origin:** Rust borrowing and the Result type.

**Native meaning:** `&T` is a shared reference and `&mut T` a mutable reference with borrowing constraints. `Result<T, E>` represents success or failure.

**Interpretation:** Declare read-only versus intended write scope; explicitly represent unsuccessful outcomes instead of manufacturing success.

```text
& production-config
&mut draft-config
Return Result<VerifiedPlan, Blocker>.
```

`Ok` requires the stated success criteria; `Err` identifies a blocker or failure. A mutable reference is not authorization. Rust's actual shared-reference rules have nuances such as interior mutability; the adapted read-only convention is deliberate. An `unsafe` label may identify elevated risk, but Rust's native unsafe operations and real-world approval are different concepts.

## 6. Context and contingencies

**Origin:** Python context managers and exception handling.

**Native meaning:** `with` enters and exits a managed context; `try/except/finally` expresses exceptional paths and cleanup. `yield` produces values incrementally while retaining generator state.

**Interpretation:** Bound temporary assumptions, specify what happens when a task cannot be completed as intended and request incremental outputs.

```python
with assume(hypothesis_is_true):
    Derive its predictions.

Now independently evaluate the hypothesis.

try:
    Verify the claims using primary sources.
except SourceUnavailable:
    Mark claims unverified.
finally:
    Separate findings from assumptions.
```

`yield findings by chapter` asks for incremental delivery where supported. Temporary assumptions must not silently become facts. A contextual exit does not erase information or undo actual side effects.

## 7. Conversational subroutines

**Origin:** BASIC's GOSUB and RETURN.

**Native meaning:** GOSUB transfers control to a subroutine while retaining a return location; RETURN resumes the caller.

**Interpretation:** Take a temporary intellectual detour, then return to the original discussion.

```text
GOSUB: Why did distributed transactions become necessary?
RETURN to our migration design with that background in mind.
```

Preserve the suspended objective and integrate relevant discoveries. Do not imply actual call-stack storage or guaranteed recall across sessions. If the return point is unclear, identify it.

## 8. Design by Contract

**Origin:** Eiffel's require, ensure, invariant and old expressions.

**Native meaning:** Preconditions express caller obligations, postconditions express guarantees on successful completion and class invariants characterize consistent object states. `old` refers to a pre-operation value in a postcondition.

**Interpretation:** Separate prerequisites from success criteria and conditions that must remain true at relevant boundaries.

```text
require
    source material available
ensure
    every material claim checked
    unsupported claims reported
invariant
    original manuscript remains unchanged
```

For conversational work, invariants may be scoped to the entire operation when stated. A contract states expectations, not proof of fulfillment. Report unmet prerequisites and guarantees explicitly.

## 9. Selection and reconciliation

**Origin:** SQL queries and relational joins.

**Native meaning:** SELECT and WHERE specify projection and filtering; outer joins retain unmatched rows from one or both sides.

**Interpretation:** Describe what information to retrieve or reconcile, including missing correspondence.

```sql
requirements LEFT JOIN implementation_evidence
  ON requirements.id = implementation_evidence.requirement_id
```

Retain requirements with no evidence. A FULL OUTER JOIN also preserves evidence with no matching requirement. Missing evidence is not evidence of falsity; SQL NULL has special three-valued logic and is not a synonym for false or zero. State matching criteria when ambiguous.

## 10. Dependencies

**Origin:** Make rules.

**Native meaning:** A target's prerequisites describe dependencies that Make considers when determining whether and how to rebuild it.

**Interpretation:** Describe prerequisite relationships without prescribing an unnecessary total order.

```makefile
publish: manuscript factual-review editorial-review
factual-review: primary-sources
editorial-review: manuscript
```

Prerequisites need not be completed in textual order. Actual scheduling, freshness, resource constraints and cycles may require separate treatment. Do not treat this as an executable Makefile.

## 11. Debugger controls

**Origin:** Interactive debuggers.

**Native meaning:** Breakpoints suspend execution; stepping controls how execution advances across calls.

**Interpretation:** Control the granularity and progression of intellectual work.

```text
Step into equation 4.
Step over standard integration identities.
Breakpoint before proposing revisions.
```

`step out` returns to the enclosing problem; `watch` asks for attention to a specified condition during the task. A breakpoint asks for a genuine pause before the specified next stage, not merely a heading. A watch does not establish background monitoring. A stack trace can reconstruct available decision dependencies, not reveal inaccessible model internals.

## 12. Version-control idioms

**Origin:** Git and related version-control practices.

**Native meaning:** Diff compares states; stash stores changes for later application; revert records a change undoing an earlier change; cherry-pick applies selected changes. Fork is a broader repository or branch metaphor.

**Interpretation:** Manage the working conceptual baseline, compare revisions and explore alternatives.

```text
Stash the implementation details.
Fork the current proposal and explore a cheaper alternative.
Diff it against the original; cherry-pick only the useful changes.
```

A conversational revert changes the working baseline, not history itself. State what should survive a rollback. Stashing or forking does not create durable storage or an actual Git branch unless that action is explicitly requested and performed.

---

Use what helps. Explain what is unclear. Leave out what adds friction.
