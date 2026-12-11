# Comments

The most-corrected thing of all, and the one nothing else checks: Pint, PHPStan and the test suite are blind to comments.

**M1 — Delete it if it:**

- restates the line or the name under it;
- justifies an ordinary default;
- narrates what you did or how you got there;
- documents how a third-party package works;
- explains how to test something, or repeats what a test already pins;
- is a prose docblock saying what a class is for.

```php
// before
/** Discovered by edalzell/laravel-features and run through Seeders::run(). */
class DogsDemoSeeder extends Seeder

// Monday, Wednesday, Friday of the current listing-local week.
$days = [1, 3, 5];

// after
class DogsDemoSeeder extends Seeder

$days = [1, 3, 5];
```

Docblocks stay only where the analyser needs them: `@return Collection<int, Foo>`, `@var`, `@param` generics.

**M2 — What survives is short and says why.** One or two lines, plain words, written for someone reading it cold in a year. Add a one-line example when the shape is not obvious. A comment earns its place when the code cannot carry the information: a magic constant's derivation, an ordering that looks arbitrary, a workaround whose reason lives elsewhere, a regex or SQL that is genuinely opaque, a non-obvious helper or piece of JS.

Prefer making the code say it — a well-named private method beats an inline block with a comment above it.

**M3 — Give the production reason.** Never justify code by a local or dev-only scenario. If the only reason is "so the seeder works", the comment is wrong or the code is.
