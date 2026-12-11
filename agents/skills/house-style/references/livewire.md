# Livewire

**L1 — A page holds view state and calls one Action.** A lookup with several steps, pricing, a delete with rules — each is an Action that returns a small object. The page does not assemble it inline or write to a model directly.

```php
// before — in the page
$start = FindFirstBookableStart::run($listing, $hours, config()->integer('…horizon_days') - 1);
$total = PriceBooking::run($listing, 1, $hours)->subtotal->format();

// after
if (is_null($slot = FindNextSlot::run($listing))) {
    return;
}
```

**L2 — A `#[Computed]` is read as a property.** `$this->bookings`, never `$this->bookings()` — calling the method skips Livewire's per-request cache. Derive related values from one computed rather than several that each re-run the query.

**L3 — Validate the payload up front.** Put the constraint in the rules; don't call the Action and swallow its `ValidationException`.

```php
// before
try {
    CreateAvailabilityWindow::run($this->listing, $start, $end);
} catch (ValidationException) {
    return;
}

// after — 'endsAt' => 'date|after:startsAt' in the rules, then
CreateAvailabilityWindow::run($this->listing, $start, $end);
```

Keep an Eloquent model out of long-lived component state where a nested DTO will do, and when a DTO keeps gaining another entity's fields, nest that entity's DTO instead of flattening.
