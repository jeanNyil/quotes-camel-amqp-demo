---
name: gortex-acme-amqp
description: "Work in the acme/amqp area — 3 symbols across 2 files (70% cohesion)"
---

# acme/amqp

3 symbols | 2 files | 70% cohesion

## When to Use

Use this skill when working on files in:
- `quotes-processor/src/main/java/org/acme/amqp/model/Quote.java`
- `quotes-processor/src/main/java/org/acme/amqp/processor/QuoteProcessor.java`

## Key Files

| File | Symbols |
|------|---------|
| `quotes-processor/src/main/java/org/acme/amqp/model/Quote.java` | Override |
| `quotes-processor/src/main/java/org/acme/amqp/processor/QuoteProcessor.java` | configure, QuoteProcessor |

## Entry Points

- `quotes-processor/src/main/java/org/acme/amqp/processor/QuoteProcessor.java::QuoteProcessor.configure`

## How to Explore

```
analyze(operation:"communities", id:"community-5")
explore(operation:"context", task:"understand acme/amqp", format:"gcx")
relations(operation:"usages", target:{symbol:"quotes-processor/src/main/java/org/acme/amqp/processor/QuoteProcessor.java::QuoteProcessor.configure"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
