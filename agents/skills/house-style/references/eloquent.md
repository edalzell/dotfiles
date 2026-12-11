# Eloquent

**E1 — A repeated or intent-bearing `where` is a named scope on the model that owns the rule.** Other models call that scope; they do not re-spell its conditions in a closure. Compose small scopes into bigger ones. A one-off clause that is already clear stays inline.

```php
// before — Listing re-spelling a rule that belongs to Host
->whereHas('host', fn (Builder $host) => $host->where('payouts_enabled', true)->whereHas('user'))

// after
->whereIn('host_id', Host::query()->takingBookings()->select('id'))
```

When re-checking state under a lock, re-fetch through the same scope that selected the row instead of repeating its conditions in PHP.

**E2 — Scopes use `#[Scope]`, are `protected`, and return `void`.**

```php
// before
public function scopeAdmins(Builder $query): Builder

// after
#[Scope]
protected function admins(Builder $query): void
```

**E3 — Formatting or a lookup used in two places is an accessor or method on the model.** Not a trait, not an inline copy.

```blade
{{-- before --}}
{{ $booking->local_starts_at->format('M j, Y g:ia') }} &ndash; {{ $booking->local_ends_at->format('g:ia') }}
@if ($photo = $listing->photos->first())

{{-- after --}}
{{ $booking->local_range }}
@if ($listing->cover_photo)
```

**E4 — Use the query helper that exists.**

| Instead of | Write |
|---|---|
| `->where('id', '!=', $id)` | `->whereKeyNot($id)` |
| `Listing::query()->whereKey($id)->lockForUpdate()->first()` | `Listing::lockForUpdate()->find($id)` |
| `$x = Model::find($id) ?? throw …` | `Model::findOrFail($id)` |
| `->whereNotIn('id', $this->unfinished($group)->select('user_id'))` | add the relation, then `->whereDoesntHave('rounds', fn …)` |
| the same query prefix written twice | hoist it and `clone` |
| `->select(DB::raw(1))` in a subquery | `whereExists` / `has` |
| an `exists()` query to compare owners | compare the foreign keys already loaded |

Skip `::query()` when static forwarding works.

**E5 — Build the attributes, write once.** Accumulate conditional attributes in an array and call `update()` a single time.

**E6 — Seeders are plain factory calls.** `->for()`, `->hasAttached()`, factory states. Not `firstOrCreate` chains or manual `attach`/`sync`.

```php
// before
$dog = Dog::firstOrCreate(['name' => $name]);
$dog->owners()->syncWithoutDetaching([$guest->id => ['role' => 'primary']]);

// after
Dog::factory()->count(2)->hasAttached($guest, ['role' => 'primary'], 'owners')->create();
```

**E7 — A value with behaviour is a value object and a cast.** Money is a `Money` with a cast and `__toString`, not integer cents formatted in each view.

**E8 — Config read in several places is exposed once on the class that owns it.** `Booking::cancellationHours()`, not `config()->integer('…cancellation_hours')` at every call site.

**E9 — Route model binding.** Type-hint the model and name the parameter after the URL segment (`/yards/{yard}` → `mount(Listing $yard)`), not `mount(int $listing)` and a lookup. Use an explicit scoped `Route::bind` when plain binding would load a record the route must not show.

**E10 — Migrations.** In an unmerged PR, changes to one table are one migration, not a stack of amendments. Columns in a logical order, timestamps last. Data seeding does not belong in a migration.
