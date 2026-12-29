# ical

[![BloodPkg](https://bloodpkg.org/badge/sv1ffff/ical.svg)](https://bloodpkg.org/pkg/sv1ffff/ical/)

Write iCalendar files from Blood: events, all-day events, repeat rules,
attendees and whole subscribable calendars.

## How it works

An `.ics` file is plain text with strict rules, and those rules are where
people get it wrong. Three of them matter:

- Lines end with CRLF, and any line longer than 75 octets is folded: a CRLF
  and a single space are inserted, and the reader joins them back.
- Text values escape backslash, semicolon and comma, and a newline becomes the
  two characters `\n`.
- `DTSTAMP`, `UID` and `PRODID` are required. A file without them is rejected.

This package does all three. Folding counts octets, not characters, and never
splits a UTF-8 character in half, which matters the moment a summary is in
Arabic.

Times are UTC. `DTSTAMP` and the calendar's generation time are parameters, not
a hidden clock read, so the output of a given call is always the same and a test
can assert on it exactly.

## Install

```blood
Package {
    name: "calendar-feed"
    entry: "calendar_feed.main"
    deps: [
        Dep { name: "ical", source: .Git { url: "https://github.com/sv1ffff/ical", tag: "v0.1.0" } }
    ]
}
```

Then `blood pkg lock`. Serving a feed over HTTP needs the `http` package;
writing to disk needs `std.sys.Fs`.

## Example

This is the whole program. Run it and `team.ics` appears next to it.

```blood
namespace calendar_feed

pub fn main() -> u8 needs { std.sys.Fs } fails { std.sys.IoError } {
    // the program name and the moment the file was written, both required
    let c = ical.Calendar.new("-//sv1ffff//calendar-feed//EN", ical.DateTime.new(2026, 1, 1, 12, 0, 0))
    c.name("Team holidays")

    let call = ical.Event.new("call-1@example.com", ical.DateTime.new(2026, 2, 3, 14, 30, 0))
    call.summary("Team call")
    call.description("Quarterly numbers, charts; everything.")
    call.location("Room 4")
    call.organizer("saif@example.com")
    call.end(ical.DateTime.new(2026, 2, 3, 15, 0, 0))
    call.attendee(ical.Attendee.named("bilal@example.com", "Bilal"))

    // every week, ten times
    let weekly = ical.Repeat.every(ical.Freq.Weekly)
    weekly.count(10)
    call.repeat(weekly)

    c.add(call)

    // a whole day, written as a date and not a time
    let holiday = ical.Event.all_day("holiday@example.com", ical.Date.new(2026, 5, 1))
    holiday.summary("Labour day")
    c.add(holiday)

    c.save("team.ics")?
    0
}
```

The output starts like this:

```
BEGIN:VCALENDAR
VERSION:2.0
PRODID:-//sv1ffff//calendar-feed//EN
CALSCALE:GREGORIAN
X-WR-CALNAME:Team holidays
BEGIN:VEVENT
UID:call-1@example.com
DTSTAMP:20260101T120000Z
DTSTART:20260203T143000Z
DTEND:20260203T150000Z
SUMMARY:Team call
DESCRIPTION:Quarterly numbers\, charts\; everything.
LOCATION:Room 4
ORGANIZER:mailto:saif@example.com
RRULE:FREQ=WEEKLY;COUNT=10
ATTENDEE:CN=Bilal:mailto:bilal@example.com
END:VEVENT
```

## What you get

- `Date` and `DateTime`, with `value()` giving `20260115` and
  `20260115T090000Z`. `DateTime.midnight` for day boundaries.
- `Event`: `new(uid, start)`, `all_day(uid, day)`, `end`, `summary`,
  `description`, `location`, `organizer`, `url`, `attendee`, `repeat`.
- `Repeat`: `every(freq)`, `interval(n)`, `count(n)`, `until(datetime)`,
  giving `FREQ=WEEKLY;INTERVAL=2;COUNT=5` and the like.
- `Attendee.of(email)` and `Attendee.named(email, name)`, which writes `CN=`.
- `Calendar`: `new(prodid, stamp)`, `name`, `add`, `len`, `to_text`, `save`.
- `esc` and `fold` on their own, if you are writing a property by hand.

## Tests

13 tests, `blood test`. No network and nothing on disk. They cover date
formatting including four-digit padding, text escaping, folding at 75 octets,
folding without splitting a UTF-8 character, the required calendar properties,
every event field, all-day events using `VALUE=DATE`, repeat rule strings,
attendees with and without a name, several events in one calendar, and the
calendar name.

```
ok listed=0 picked=13 executed=13 passed=13 failed=0
```

`blood check` and `blood lint` are clean.

Beyond the tests I generated a real file and checked it the way a reader would:
CRLF on every line, no line over 75 octets, every `BEGIN` matched by an `END`,
all three required properties present, and the folded text unfolding back to the
original.

## Limits

- Times are UTC. Named time zones with `TZID` and daylight saving are not
  handled yet, so write times in UTC or convert before building the event.
- Repeat rules cover `FREQ`, `INTERVAL`, `COUNT` and `UNTIL`. `BYDAY`, `BYMONTH`
  and the other selectors are not written.
- Writing only. There is no reader, so this makes calendars rather than parsing
  someone else's.
- No alarms, no attachments, no time zone components.

## License

MIT. See LICENSE.
