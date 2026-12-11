# PHP

**P1 — Assign inside the guard; `is_null()` and `empty()`.**

```php
// before
$sessionId = $booking->stripe_checkout_session_id;

if ($sessionId === null) {

// after
if (is_null($sessionId = $booking->stripe_checkout_session_id)) {
```

Same for `throw_unless(is_string($intent = …))`, and `empty($commands = $this->discoverCommands())` rather than `=== []`. Keep `=== ''` for strings. For user input held in component state, `filled($this->dogIds)` / `blank()` read better still.

**P2 — Check for the framework helper before hand-rolling.** If something feels like plumbing, search the docs first.

| Instead of | Write |
|---|---|
| `if ($ok) { Enabled::dispatch($host); }` | `Enabled::dispatchIf($ok, $host)` |
| `(int) config('listings.max_offset')` | `config()->integer('listings.max_offset')` |
| `PREFIX.Str::lower(Str::random(16))` | `str(Str::random(16))->lower()->prepend(PREFIX)->toString()` |
| a ternary that coerces two shapes | `throw_unless(is_string($x = …))` |
| `Log::error(…)` then `report($e)` | `Context::add(…)` then `report($e)` alone, in one `catch (Throwable)` |
| `app(Thing::class)->method()` | the facade, where one exists |
| a closure route that redirects | `Route::redirect()` / `Route::view()` |
| `$x === '' ? null : $x` | `$x ?: null` / `blank()` |

**P3 — Chains.** One line while it fits in about 100 characters; past that, one call per line. Never split a chain that fits. If any argument of a call spans lines, every argument gets its own line.

**P4 — Variables.**

- Never reassign a parameter. Derive a new local where it is used.
- Inline a temporary that is used once.
- Resolve a repeated `app(X::class)` / `Gate::forUser($user)` once — or drop it if the model already has the data.

```php
// before
$dogs = $dogs->unique('id')->values();   // top of handle()

// after
$count = $dogs->unique('id')->count();   // where it is needed
```

**P5 — Separate early returns beat one compound condition.**

```php
// before
return ! is_null($providerAt) && ! is_null($featureAt) && $providerAt < $featureAt;

// after
if (is_null($providerAt = $this->position($provider))) {
    return false;
}

if (is_null($featureAt = $this->position($feature))) {
    return false;
}

return $providerAt < $featureAt;
```

**P6 — Fluent returns.** A mutator returns `$this` so calls chain. Don't mutate an object passed in; return a new one. Order of preference: fluent return → `tap()` only when the callee cannot return `$this` → never a temporary variable whose only job is to be returned.

```php
// before
return tap($this->rounds()->create([…]), fn (Round $round) => $round->scheduleNext());

// after — scheduleNext(): self
return $this->rounds()->create([…])->scheduleNext();
```

**P7 — A literal hour, size or limit that repeats is a private constant.**

**Types.** Type every closure and arrow-function parameter and every property. A method that yields one thing returns that thing and the caller wraps it (`pin(): MapPin`, not `pin(): array` returning `[new MapPin]`). Satisfy PHPStan with types or a `@phpstan-type` alias, not a temporary variable or an ignore.
