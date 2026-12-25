# almanac-mbt

[![CI](https://github.com/connect0459/almanac-mbt/actions/workflows/ci.yml/badge.svg)](https://github.com/connect0459/almanac-mbt/actions/workflows/ci.yml)
[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](https://github.com/connect0459/almanac-mbt/blob/main/LICENSE)
[![docs](https://img.shields.io/badge/docs-mooncakes.io-green)](https://mooncakes.io/docs/connect0459/almanac)

A date and time library for MoonBit: calendar and clock values, durations, IANA time zones, `strftime`-style formatting and parsing, and cron schedules.

## Packages

| Package | Import alias | Description |
| :--- | :--- | :--- |
| `connect0459/almanac` | `@almanac` | Re-exports of the everyday types: `Weekday`, `Month`, `NaiveDate`, `NaiveTime`, `NaiveDateTime`, `TimeDelta`, `Period`, `TimeZone`, `Utc`, `FixedOffset`, `Location`, `DateTime`, `MappedLocalTime` |
| `connect0459/almanac/core` | `@core` | Calendar and clock primitives with no time zone: `NaiveDate`, `NaiveTime`, `NaiveDateTime`, `TimeDelta`, `Period`, `Weekday`, `WeekdaySet`, `Month`, `IsoWeek`, `NaiveWeek` |
| `connect0459/almanac/tz` | `@tz` | Time zones: the `TimeZone` trait, `Utc`, `FixedOffset`, `FixedZone`, `Location` (embedded IANA tz database), `PosixTz`, `DateTime[Tz]`, `MappedLocalTime`, and `Local` (the host's zone) |
| `connect0459/almanac/format` | `@format` | `strftime`-style formatting and parsing, RFC 3339, RFC 2822 and HTTP dates, plus the default-layout and duration parsers |
| `connect0459/almanac/cron` | `@cron` | Cron expressions: `Cron::parse`, then `matches` and `next` over a zoned `DateTime[Tz]` |

The root package `@almanac` is a thin entry point: importing it alone gives you the everyday date, time, duration and zoned datetime types, while the functions and the rest of each API live in the packages that define them.

## Re-exported types

`Weekday`, `Month`, `NaiveDate`, `NaiveTime`, `NaiveDateTime`, `TimeDelta` and `Period` (from `core`), and `TimeZone`, `Utc`, `FixedOffset`, `Location`, `DateTime` and `MappedLocalTime` (from `tz`). They are aliases of the original types, so a value from `@almanac` is interchangeable with the same type from `@core` or `@tz`. Functions such as `format_date_time` and `parse_rfc3339` are not re-exported; import `connect0459/almanac/format` for them.

## Installation

```sh
moon add connect0459/almanac
```

Then declare the packages you need in your `moon.pkg`:

```mbt nocheck
///|
import {
  "connect0459/almanac", // everyday types
  "connect0459/almanac/format", // formatting and parsing
  // "connect0459/almanac/core",
  // "connect0459/almanac/tz",
  // "connect0459/almanac/cron",
}
```

## Package aliases

A package imported as `connect0459/almanac/core` is referred to as `@core` by default. That is also the name of the standard library's `moonbitlang/core`, so a project that uses both can give this one its own alias in `moon.pkg`:

```text
import {
  "connect0459/almanac/core" @almanac_core,
  "connect0459/almanac/tz" @almanac_tz,
}
```

## Using the root package alone

```mbt check
///|
test {
  let date = @almanac.NaiveDate::from_ymd(2024, 3, 5).unwrap()
  let time = @almanac.NaiveTime::from_hms(9, 5, 7).unwrap()
  let naive = @almanac.NaiveDateTime::new(date, time)
  assert_eq(naive.to_string(), "2024-03-05 09:05:07")
  let tokyo = @almanac.FixedOffset::east(9 * 3600).unwrap()
  let dt = @almanac.DateTime::from_timestamp(0L, 0, tokyo).unwrap()
  assert_eq(dt.hour(), 9)
}
```

## Time zones, formatting and cron

Build a zoned value, format it, and ask a cron schedule for its next fire time:

```mbt check
///|
test {
  let tokyo = @tz.Location::load("Asia/Tokyo").unwrap()
  let dt = @tz.DateTime::from_ymd_hms(2024, 3, 8, 9, 40, 0, tokyo)
    .single()
    .unwrap()
  assert_eq(@format.to_rfc3339(dt), "2024-03-08T09:40:00+09:00")
  let weekdays = @cron.Cron::parse("30 9 * * mon-fri")
  let next = weekdays.next(dt).unwrap()
  assert_eq(@format.to_rfc3339(next), "2024-03-11T09:30:00+09:00")
}
```

A local time can fall in a DST gap or fold, so constructors that take local components return a `MappedLocalTime` that you reduce with `single`, `earliest` or `latest`.

## Compatibility

- The library is tested on the `js`, `wasm`, `wasm-gc` and `native` backends. `Local`, the host's zone, is read from `$TZ` or `/etc/localtime` on `native` (on Windows, from the system zone's key name when `$TZ` is unset), from the runtime's `Intl` zone name on `js`, and from `$TZ` alone on `wasm` and `wasm-gc`.
- The embedded tz database is a snapshot; regenerate it with `just gen-tzdata <zoneinfo dir>`.
- While the major version is `0`, a minor release may contain breaking changes to the public API.

## Documentation

Each public package has a `README.mbt.md` with a key-types overview, usage examples and a full API reference. Start with `core` for the value types and `tz` for zones.

## Contributing

See [CONTRIBUTING.md](https://github.com/connect0459/almanac-mbt/blob/main/CONTRIBUTING.md).

## License

[Apache-2.0](https://github.com/connect0459/almanac-mbt/blob/main/LICENSE)
