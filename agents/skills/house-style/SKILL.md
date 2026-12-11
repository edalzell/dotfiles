---
name: house-style
description: >-
  Erin's PHP / Laravel / Blade / Livewire code style, learned from the fixes
  Erin asks for in review. Read before writing or reviewing any PHP, Blade or
  Livewire code in any project, and before opening a PR that touches it. Covers
  idiom (collections, Carbon, Eloquent scopes, framework helpers), where logic
  lives (model, enum, policy, Action, small object), naming, comments and test
  style, plus a lint script and a reviewer brief that check a diff against it.
---

# House style

Every rule here is a correction Erin has made more than once. A project's own instructions win where they disagree.

## How to use it

1. **Before writing**, read the reference for each area you are about to touch (list at the bottom). They are short.
2. **Before opening a PR**, run `~/.agents/skills/house-style/scripts/lint` from the repo. `FAIL` lines must be fixed; `note` lines are a prompt to look, not a verdict. With no arguments it checks the working tree against the merge-base with `main`; `lint <base> [<head>]` checks a range.
3. **Then have it read cold.** Dispatch a sonnet subagent with [reviewer.md](reviewer.md) as its brief. The session that wrote the code is the worst reader of it. Fix what it finds before the PR opens.
4. **When Erin corrects style again**, add the before → after to the matching reference in the same turn — and a lint rule if a grep can catch it.

A subagent does not inherit this skill. Any prompt that asks one to write PHP or Blade must tell it to read this file.

## The ones that keep coming back

Ordered by how often they were corrected.

- **Name it for what it is.** Plain domain word, no padding, and rename everywhere. `DemoteEditedListing` → `ResubmitListing`, `bool $ready` → `bool $payoutsEnabled`, `publiclyVisible` → `visible`. → [naming](references/naming.md)
- **Delete the comment.** If it restates the code, justifies a default, narrates what you did, or documents a package, it goes. A survivor is one short line of why. → [comments](references/comments.md)
- **An array with known keys is a small object.** `[$cursor, $range->startsAt]` read back as `$free[0]` → `new FreeRange($cursor, $range->startsAt)`. → [structure](references/structure.md)
- **Assign inside the guard, `is_null()` not `=== null`.** `if (is_null($id = $booking->session_id))`. → [php](references/php.md)
- **Delete what nothing calls.** Dead props, guards for impossible states, speculative parameters, needless nullability. → [structure](references/structure.md)
- **No logic in Blade.** No `@php`. Values come from a `#[Computed]`, a model accessor, an enum method or a component class. → [blade](references/blade.md)
- **Behaviour lives on whatever owns the data.** A repeated `where` is a scope on the owning model; a label or variant is a method on the enum; a rule is on the policy. → [eloquent](references/eloquent.md), [structure](references/structure.md)
- **Use the component that exists** before writing utility classes; add a prop if a variant is missing. → [blade](references/blade.md)
- **Reach for the framework helper first.** `dispatchIf`, `config()->integer()`, fluent `str()`, `throw_unless`, `whereKeyNot`, `->each->`, `sortBy('key')`, `@class`. If it feels hand-rolled, search the docs. → [php](references/php.md), [collections](references/collections.md)
- **Carbon: short comparisons.** `->lte()`, `->gt()`, never `->lessThanOrEqualTo()` or `now() <= $x`. → [carbon](references/carbon.md)
- **Don't test the framework, wording or layout.** → [tests](references/tests.md)

## References

[blade](references/blade.md) · [carbon](references/carbon.md) · [collections](references/collections.md) · [comments](references/comments.md) · [eloquent](references/eloquent.md) · [livewire](references/livewire.md) · [naming](references/naming.md) · [php](references/php.md) · [structure](references/structure.md) · [tests](references/tests.md)
