# Blade

**B1 — No `@php` in a view.** A view prints prepared values. Compute in a Livewire `#[Computed]`, a model accessor, or the constructor of a class-based component.

```blade
{{-- before --}}
@php($photoCount = $this->listing->photos->count())
@php $listings = Listing::visible()->latest()->take(3)->get(); @endphp

{{-- after --}}
{{ $this->photoCount }}        {{-- #[Computed] public function photoCount(): int --}}
<x-featured />                 {{-- class Featured extends Component, query in __construct --}}
```

A component that reads config, calls an Action or computes anything gets a `View\Components` class; an anonymous component only arranges markup.

**B2 — `@class` for conditional classes.** One ternary entry for two exclusive classes, not two mirrored boolean keys.

```blade
{{-- before --}}
<div class="border-l-2 px-3 {{ $day['isToday'] ? 'border-b-sun bg-warning-soft' : 'border-line' }}">

{{-- after --}}
<div @class(['border-l-2 px-3', $day['isToday'] ? 'border-b-sun bg-warning-soft' : 'border-line'])>
```

**B3 — Use the component or CSS class that exists.** Before writing utility classes for a card, section, badge, button or field, look for the project's component. If a variant is missing, add a prop to the component; don't copy its classes onto a raw element. The same class string in two views is a component waiting to be extracted.

```blade
{{-- before --}}
<span class="rounded-full border-2 px-2.5 py-0.5 text-xs">{{ $tag }}</span>
<x-ui.button class="w-full">

{{-- after --}}
<x-ui.badge>{{ $tag }}</x-ui.badge>
<x-ui.button full>
```

**B4 — Labels, variants and case checks live on the enum.**

```blade
{{-- before --}}
@php $color = match ($status) { BookingStatus::Confirmed => 'green', … }; @endphp
@if (in_array($stage, [GuestBookingStage::Upcoming, GuestBookingStage::Active], true))

{{-- after --}}
<x-ui.badge :variant="$status->variant()">{{ $status->label() }}</x-ui.badge>
@if ($stage->showsAccess())
```

**B5 — Gate once, not per field.** Decide what a viewer may see in an Action or policy and hand the view an already-gated object. No `@can` wrapped around a data lookup in the template — a template can forget a gate; an object that never held the value cannot leak it.

```blade
{{-- before --}}
@can('viewContact', $booking) @if ($phone = $booking->guest?->phone) … @endif @endcan

{{-- after --}}
@if ($this->visit->guestPhone) … @endif     {{-- visit built by PresentVisit::run($booking, $viewer) --}}
```

**B6 — Small things.** `:$listing`, not `:listing="$listing"`. No `@props` in a partial pulled in with `@include` — it does nothing there.

**B7 — A component that knows its audience picks its own link.** The caller does not pass a URL the component could work out. Render the body once and overlay a stretched link rather than duplicating the markup in a linked and an unlinked branch.
