[tl;dr jump to the examples](#Examples)

### Table of Contents
- [Placeholders](#Placeholders)
- [Examples](#Examples)

## Placeholders

The following placeholders are available. Assume the playtime is 1 day 2 hours 3 minutes and 4 seconds.

- `{0}`: Normal (example: `{0}` becomes `1.02:03:04` (Output differs depending on your regions))
- `{1}`: Total days in decimal (example: `{1}d` becomes `1.08546296296296d`)
- `{2}`: Total hours in decimal (example: `{2}h` becomes `26.0511111111111h`)
- `{3}`: Total minutes in decimal (example: `{3}m` becomes `1563.0666666666667m`)
- `{4}`: Total seconds (example: `{4}s` becomes `93784s`)

All placeholders follow C# formatting: `{index[,width][:formatString]}`. See [here](https://learn.microsoft.com/en-us/dotnet/standard/base-types/composite-formatting#format-item-syntax) for more details.

For `{0}`, `formatString` follows [standard TimeSpan](https://learn.microsoft.com/dotnet/standard/base-types/standard-timespan-format-strings#the-general-short-g-format-specifier) and [custom TimeSpan](https://learn.microsoft.com/dotnet/standard/base-types/custom-timespan-format-strings).

For the rest of the placeholders, `formatString` follows [standard numeric](https://learn.microsoft.com/dotnet/standard/base-types/standard-numeric-format-strings) and [custom numeric](https://learn.microsoft.com/dotnet/standard/base-types/custom-numeric-format-strings).

While the linked documentations above is meant to be as complete as possible, it would take a huge amount of time just to form a valid format from the documentations alone if you have no programming background. Therefore it's recommended (and easier!) to copy the examples below to the settings and make adjustment to match your liking, or just ask AI.

## Examples

Assume the playtime is 1 day 2 hours 3 minutes and 4 seconds.

- `{0:%d}d {0:hh}h {0:mm}m {0:ss}s` > `1d 02h 03m 04s`
- `{2:000}h {0:mm}m` > `026h 03m`
- `{2:0}hr {0:%m}m {0:%s}s` > `26hr 3m 4s`
- `{2:#.#} hours` > `26.1 hours`
- `{4:N0} seconds` > `93784 seconds`
- `{4:0,0} seconds` > `93,784 seconds`