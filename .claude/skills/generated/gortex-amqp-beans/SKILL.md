---
name: gortex-amqp-beans
description: "Work in the amqp/beans area — 4 symbols across 1 files (83% cohesion)"
---

# amqp/beans

4 symbols | 1 files | 83% cohesion

## When to Use

Use this skill when working on files in:
- `quotes-processor/src/main/java/org/acme/amqp/beans/QuoteHelper.java`

## Key Files

| File | Symbols |
|------|---------|
| `quotes-processor/src/main/java/org/acme/amqp/beans/QuoteHelper.java` | price, id, QuoteHelper, createQuote |

## Entry Points

- `quotes-processor/src/main/java/org/acme/amqp/beans/QuoteHelper.java::QuoteHelper.createQuote`

## How to Explore

```
analyze(operation:"communities", id:"community-2")
explore(operation:"context", task:"understand amqp/beans", format:"gcx")
relations(operation:"usages", target:{symbol:"quotes-processor/src/main/java/org/acme/amqp/beans/QuoteHelper.java::QuoteHelper.createQuote"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
