# Tests

**T1 — Test our code, not the platform.** No test whose subject is the framework, a package, a UI-library component, PHP's own data, or test plumbing: a relation resolving, a Flux tab switching, markup being escaped, a `tearDown` reset. A default we set, a cast we configured, a lock we placed *is* ours.

**T2 — No tests for wording, layout or content.** Label text, copy, spacing, hover and tab behaviour, lazy loading, schema shape, seeders, CMS pages. Test the logic behind a label — the link, the total, the timezone, the rule. A data migration that rewrites existing rows is the exception.

**T3 — The test file mirrors the source file's path and name.** `manage.php` → `ManageTest`.

**T4 — Shared setup lives in one place.**

```php
// before — in every test
Listing::factory()->for($host)->create(['status' => ListingStatus::Live, 'approved_at' => now()]);

// after
Listing::factory()->live()->for($host)->create();
```

- Repeated attributes → a factory state.
- Repeated fixtures → `beforeEach`, handed over on `$this`.
- Environment that mirrors a real site (config, published assets, repeated mocks) → `TestCase`, a trait or an abstract case, and load shipped defaults from source instead of copying them.
- A pure builder → a class in the tests namespace, never a global function.
- Setup first in the file, helpers last.

**T5 — One small test per behaviour, at the right layer.** Test a policy or a rule class directly rather than every branch through HTTP or Livewire. Assert the minimum. Delete mock-only wiring tests and near-duplicates. A fast deterministic test (lock placement via the query log) beats a slow race.

**T6 — It must be able to fail.** A regression test reproduces the actual failure and goes red without the fix; it never just asserts statement order. Expected values are written out, not computed by the code under test. Don't mock framework internals with a guessed shape — call the real thing.

**T7 — Assert an exception with `toThrow`.**

```php
// before
try {
    (new DeactivateUser)->handle($guest);
} catch (ValidationException $e) {
    expect($e->errors())->toHaveKey('bookings');
}

// after
expect(fn () => (new DeactivateUser)->handle($guest))
    ->toThrow(ValidationException::class, 'Cancel your upcoming bookings before deactivating.');
```

A fake of ours follows Laravel's shape — `Stripe::fake()` with a fluent API, like `Http::fake()` — not a global helper taking keyed arrays. Build fakes from what the suite already has before adding a dev dependency.
