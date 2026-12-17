# Mission Logs

Individual bridge and mission log entries are stored here as separate, append-only files.

## Filename convention

`YYMMMDD-h.mm(am|pm)+ss.LOG`

Example: `26DEC17-3.36pm+34s.LOG`

- Date uses a two-digit year and three-letter uppercase month.
- Time uses the local 12-hour clock, lowercase `am` or `pm`, and seconds.
- Each entry gets its own file. Existing log files are not overwritten.
- Log text preserves the captain's wording; any added metadata is clearly identified.
