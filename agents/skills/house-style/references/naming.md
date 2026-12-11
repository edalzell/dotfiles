# Naming

The single most-corrected area, and no tool can check it. Before settling on a name, say out loud what the thing is.

**N1 — Name it for what it is, does or returns, in the plain domain word.**

| Before | After | Why |
|---|---|---|
| `DemoteEditedListing` | `ResubmitListing` | the domain outcome, not the mechanism |
| `AssertListingGoLive` | `AssertListingMayGoLive` | reads as a sentence |
| `stampsFor($status)` | `attributesForBecoming($next)` | says what it returns |
| `bool $ready` | `bool $payoutsEnabled` | the column it sets |
| `publiclyVisible` | `visible` | no qualifier padding |
| `$triplet`, `$pair` | `$candidate` | role, not shape |
| `$ours` / `$theirs` | `$providerAt` / `$featureAt` | meaning, not ownership |
| `clip` | `lastWeek` | what it holds |
| `FreeRange` (once used for more) | `TimeRange` | accurate for every caller |
| `diff()` that echoes | `printDiff()` | print vs return, create vs build |

- A rate is called a rate, a count a count.
- A column is named for the value it stores, matching the attribute it copies.
- Match sibling vocabulary: if the events are `PayoutsEnabled` / `PayoutsRevoked`, the flag is `$payoutsEnabled`.
- **When a name changes, change it everywhere** — tests, views, CSS comments, options and flags that carry the same concept. A half-renamed concept is worse than the old name.

**N2 — Use the framework's or package's own word** for a concept it already names, even if that collides with another symbol. A collision is a reason to qualify the other thing, not to misname this one.

**N3 — Enum cases: two words at most.**

**N4 — Route names follow the resource convention** (`resource.action`, `parent.child.action`, audience as a prefix, named after the URL segment). The global instructions carry the detail.

**N5 — Alphabetical within visibility.** Members, promoted constructor properties, `@props` keys, constants and named arguments. Lifecycle method first; `#[Computed]` after ordinary methods. The global instructions carry the detail.
