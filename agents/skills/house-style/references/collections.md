# Collections

**K1 — Higher-order message when the closure only calls one method.**

```php
// before
->each(fn (AvailabilityWindow $window) => $window->clearRange($start, $end))
->filter(fn (TimeRange $range) => ! $range->isEmpty())

// after
->each->clearRange($start, $end)
->reject->isEmpty()
```

**K2 — Shape data with a pipeline.** Not `foreach` with an `if`, not `array_filter` / `array_values` / `array_map` nests, not build-an-array-then-loop.

```php
// before
foreach (self::SECTIONS as $group) {
    if (($sections[$group] ?? []) !== []) {
        $blocks[] = implode(PHP_EOL, $sections[$group]);
    }
}

// after
collect(self::SECTIONS)
    ->filter(fn (string $section) => $sections->has($section))
    ->map(fn (string $section) => $sections->get($section)->implode(PHP_EOL))
```

**The exception: a loop that threads state between iterations is a plain `foreach`.** A cursor, a running total that decides the next step. Never `reduce()` with a keyed-array accumulator — two local variables read better.

```php
// before
$walk = $booked->reduce(function (array $walk, OccupyingRange $range): array {
    …
    return $walk;
}, ['cursor' => $startsAt, 'free' => collect()]);

// after
$cursor = $startsAt;
$free = collect();

foreach ($booked as $range) {
    if ($range->startsAt->gt($cursor)) {
        $free->push(new TimeRange($cursor, $range->startsAt));
    }

    $cursor = $range->endsAt;
}
```

For two values, an early-return guard beats building a collection just to filter it.

`array_map` / `array_values` are acceptable where a method must return a typed `list<T>` and PHPStan loses the list type through `collect()->all()`. That is a tooling exception, not a preference.

**K3 — Sort and pluck by name.** `->sortBy('startsAt')`, not `->sortBy(fn ($r) => $r->startsAt->getTimestamp())`, and never `usort`. Carry the sort key on the item rather than a `[key, value]` pair.

**K4 — `->when()` keeps a conditional step in the chain.**

```php
// before
if ($base) {
    $classes = $classes->filter(fn (string $class) => $this->isConcrete($class, $base));
}

// after
->when($base, fn (Collection $classes) => $classes->filter(…))
```

**K5 — A run of near-identical calls is one keyed map and an `each`.** Repeated `$this->app->bind(…)` lines, repeated registrations.
