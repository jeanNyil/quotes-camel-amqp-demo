---
name: gortex-amqp-producer-streamquotes
description: "Work in the amqp/producer · streamQuotes area — 5 symbols across 1 files (100% cohesion)"
---

# amqp/producer · streamQuotes

5 symbols | 1 files | 100% cohesion

## When to Use

Use this skill when working on files in:
- `quotes-producer/src/main/java/org/acme/amqp/producer/QuotesResource.java`

## Key Files

| File | Symbols |
|------|---------|
| `quotes-producer/src/main/java/org/acme/amqp/producer/QuotesResource.java` | GET, quote, streamQuotes, QuotesResource, Produces |

## How to Explore

```
analyze(operation:"communities", id:"community-8")
explore(operation:"context", task:"understand amqp/producer · streamQuotes", format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
