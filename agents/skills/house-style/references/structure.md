# Structure — where code lives

**S1 — Behaviour lives on whatever owns the data.** A rule about a model is on the model; a label or a case check is on the enum; who-may-do-what is on the policy. Callers delegate in one line.

- Pass the model, not its id or a handful of its attributes. The owner derives what it needs.
- Don't pass what the context already knows — the authenticated user, a value on the object.
- Normalise input once, in the constructor or a property hook, so no caller repairs it.

**S2 — An array with known keys, passed between our own classes, is a small object.** Named, typed, readonly properties; put the predicate on it.

```php
// before
return ['id' => $listing->id, 'title' => $listing->title, 'lat' => $pin->lat, 'lng' => $pin->lng];
$free->filter(fn (array $range) => $range[1]->gt($range[0]));

// after
return new MapPin(id: $listing->id, lat: $pin->lat, lng: $pin->lng, title: $listing->title);
$free->reject->isEmpty();
```

Which kind: a plain `readonly class` for an internal value; `spatie/laravel-data` only at a boundary — a request, serialisation, Livewire state. No `Data` suffix. Build from a model with `Data::from($model)`. Arrays stay only where the framework requires one.

**S3 — Delete what nothing calls.** A prop nothing passes, a guard for a state that cannot happen, a parameter or branch for a case nothing uses, a nullable column that is always set (and its null checks), a line copied from a sibling whose result nobody reads. A test is not a caller.

**S4 — When to extract.**

- **2 repeats of a domain expression** → one named private method (`$this->dayStart($date)`), or a static/enum method when two classes share it.
- **3 examples** → a new class or abstraction. Not before: no custom collection for one method with one caller.
- **Never** wrap a single framework call, and delete one-line private wrappers around a constructor or a config read.
- A long `handle()` splits into private steps named for what each asserts or does. A named method beats an inline block with a comment.

**S5 — Routes hold no closures.** An invokable class or an Action, `Route::view`, `Route::redirect`. Not `[Class::class, 'handle']`.

**S6 — Call an Action with `::run()`**, never `app(Action::class)->handle()`. One Action carries `handle()` and its `asController`; split out a separate entrypoint only when the constructor needs something the route must not build.

**S7 — Side effects go through an event.** An Action dispatches a domain event and a queued listener sends the notification; no `notify()` inline in an Action or a page. Add the event when a listener needs it, not before.

**S8 — A rule that is not form validation throws a named domain exception** carrying its reasons; each caller presents them. Don't fake a `ValidationException`.

**S9 — Authorise in route middleware**, not `abort_if` at the top of each controller.

**S10 — An enum instead of a free string, a pair of booleans, or a nullable bool.** `higher_is_better` → `Direction`; "improved / unchanged / declined" is not `?bool`.

**S11 — Mirror the nearest sibling, and keep the diff small.** Copy the idiom the closest comparable class or test already uses. Don't restyle code you are not changing; a precursor refactor is its own PR.

**S12 — Derive from the source of truth** rather than store a second copy of the same data.

## Not a fix

- A facade for a vendor SDK "for consistency" — keep it injected.
- One service wrapping a whole SDK — keep narrow per-purpose dependencies.
- Teaching a generic package about another package — that belongs in the consuming app.
- Alphabetising a list whose order is load order.
