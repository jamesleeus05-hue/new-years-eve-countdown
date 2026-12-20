# New Year's Eve Countdown

> Live New Year's Eve countdown with world clocks, custom countdowns, shared midnight rooms, and time capsules.

**Try it live:** https://newyearcountdown.live/

## What's in this repo

- [`data/world-midnight-2027.csv`](data/world-midnight-2027.csv) — when New Year's Day 2027 begins in 33 major cities, sorted by UTC time, with IANA time zones and UTC offsets.
- [`prompts/time-capsule-prompts.md`](prompts/time-capsule-prompts.md) — 40 reflection, wish, and message prompts for sealing a Time Capsule before midnight.

## About New Year's Eve Countdown

New Year's Eve Countdown is a free browser countdown for ringing in 2027 and beyond:

- See the exact time remaining in days, hours, minutes, and seconds, plus a world midnight map and timetable that follows 2027 arriving across time zones.
- Set an Early Midnight or custom countdown, and share the moment with Private Relay Rooms, a sealed New Year 2027 Time Capsule, or a personalized fireworks card.
- Use Clock & TV mode for parties and countdown streaming, with pages in 11 languages.

## Notes on the midnight table

- Times are for local midnight on **2027-01-01** and are computed from the IANA time zone database, including daylight saving where it applies on December 31, 2026 / January 1, 2027.
- `utc_offset_on_2026_12_31` is the offset in effect at that local midnight. `utc_midnight` is the same instant in UTC.
- The 33 cities are a readable subset of the world's time zones, not an exhaustive list. Add your own using any IANA zone with Python's `zoneinfo` or your preferred calendar library.

## Feedback

Spotted a city or time zone you want added? Open an issue or use the live tools at [newyearcountdown.live](https://newyearcountdown.live/).
