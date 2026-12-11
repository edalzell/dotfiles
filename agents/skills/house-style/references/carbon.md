# Carbon

**C1 — Short comparison methods.** `gt gte lt lte eq ne`. Never the long names, never `isBefore`/`isAfter`, never an operator against `now()`. Tests included.

```php
// before
$endsAt->lessThanOrEqualTo($startsAt)
$start->equalTo($instant)
now() <= $booking->starts_at

// after
$endsAt->lte($startsAt)
$start->eq($instant)
$booking->starts_at->gte(now())
```

Compare the Carbons, not their formatted strings: `$start->eq($this->startsAt())`, not `$start->format('H:i') === $this->startTime`.

`isPast()` / `isFuture()` are fine, but they are strict — check the boundary before swapping one in for `lte`/`gte`.

**C2 — A stepped range is a `CarbonPeriod`.**

```php
// before
for ($candidate = $dayStart; $candidate->lt($dayEnd); $candidate = $candidate->addMinutes(30)) {
    $candidates->push($candidate);
}

// after
$dayStart->toPeriod($dayEnd, 30, 'minutes')->excludeEndDate()->toArray()
```

**C3 — Type-hint `CarbonImmutable`.** Not `Carbon`, and not `CarbonInterface` — that lets a mutable instance slip in.

**C4 — Let Carbon format and count.** A date format string instead of hand-built hour or am/pm text; a `CarbonInterval` instead of multiplying units into a day count (`* 7`).

```php
// before
$text = (string) ($hour % 12 === 0 ? 12 : $hour % 12);

return $withMeridiem ? $text.($hour % 24 < 12 ? 'am' : 'pm') : $text;

// after
return CarbonImmutable::createFromTime($hour % 24)->format($withMeridiem ? 'ga' : 'g');
```

## Not a fix

`between()` does not replace a range-overlap test. It checks one point; `$a->startsAt->lt($end) && $a->endsAt->gt($start)` stays.
