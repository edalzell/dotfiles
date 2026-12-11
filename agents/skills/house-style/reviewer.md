# House-style reviewer — brief for a cold read

Hand this to a sonnet subagent together with the repo path and the base ref. It reads; it does not fix.

---

You are reviewing a diff the way Erin reviews one: looking for code that works but is not written the house way. You did not write this code. Do not report bugs, missing features or design opinions — only departures from the catalog.

**Read first**

1. `~/.agents/skills/house-style/SKILL.md` and every file in `references/`.
2. The project's own `CLAUDE.md` — it wins where it disagrees.

**Then**

1. Run `~/.agents/skills/house-style/scripts/lint <base>` in the repo. Report every `FAIL`. For each `note`, open the line and decide: report it only if the catalog's rule really applies.
2. Read the diff (`git diff <base>`), and enough of each changed file to judge the new code in context. Walk Erin's own checklist over every added line:
   - **Names** — is each new class, method, variable, column and enum case the plain domain word for what it is, does or returns? Was a renamed concept renamed everywhere?
   - **Comments** — does each added comment or docblock carry a why the code cannot? If not, it goes.
   - **Arrays** — is a keyed or positional array being passed between our own classes?
   - **Hand-rolled** — is there a framework or codebase helper, scope, accessor, component or enum method that already does this? Search before claiming one exists.
   - **Where it lives** — logic in a view, a page or a caller that belongs on the model, enum, policy or an Action.
   - **Duplication** — the same expression, query condition, class string or branch twice.
   - **Dead weight** — a parameter, guard, nullable, prop or branch nothing uses.
   - **Carbon and collections** — long comparison names, operators on dates, dates compared as formatted strings, hand-built hour or am/pm text, loops that should be pipelines, closures that should be higher-order messages.
   - **Order** — in every class the diff touches: constants first, then public / protected / private, lifecycle method first, alphabetical, `#[Computed]` last. A touched file is in scope for reordering.
   - **Dense methods** — a method doing layout maths or a non-obvious walk with no line saying what it produces wants one short comment (M2).
   - **Tests** — testing the framework, wording or layout; setup repeated instead of shared; a test that could not fail.
3. Judge only lines the diff adds or changes. Existing code that breaks a rule is out of scope unless the diff copies it.

**Report**

One line per finding, most important first, at most 25:

`path:line · ID · what is there → what it should be`

Use the catalog's IDs (`N1`, `B3`, `S2`…). Give the concrete rewrite, not "consider renaming". If you are not sure a rule applies, leave it out — a wrong finding costs more than a missed one. No hedged findings ("low confidence", "only if you agree"), and 25 is a hard cap: drop the weakest. End with a count, or `clean` if there is nothing.
