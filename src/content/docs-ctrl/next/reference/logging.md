---
title: Logging
order: 6
---

Rugix Ctrl and Rugix Bundler log to stderr. Two environment variables configure the output:

| Variable           | Description                                                                                                                                                                                                                        |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `RUGIX_LOG`        | Which events to log, as [`tracing` filter directives](https://docs.rs/tracing-subscriber/latest/tracing_subscriber/filter/struct.EnvFilter.html#directives), for example `debug` or `info,rugix_bundle=trace`. Defaults to `info`. |
| `RUGIX_LOG_FORMAT` | `compact` (default) or `full`. The full format adds timestamps and span fields.                                                                                                                                                    |

`rugix-bundler --log-level` takes precedence over `RUGIX_LOG`.
Colors follow the [`NO_COLOR`](https://no-color.org/) and [`CLICOLOR`](https://bixense.com/clicolors/) conventions.
