---
name: gortex-amqp-model-quote
description: "Work in the amqp/model · Quote area — 5 symbols across 1 files (73% cohesion)"
---

# amqp/model · Quote

5 symbols | 1 files | 73% cohesion

## When to Use

Use this skill when working on files in:
- `quotes-processor/src/main/java/org/acme/amqp/model/Quote.java`

## Key Files

| File | Symbols |
|------|---------|
| `quotes-processor/src/main/java/org/acme/amqp/model/Quote.java` | Quote, id, toString, price, Quote.<init> |

## How to Explore

```
analyze(operation:"communities", id:"community-4")
explore(operation:"context", task:"understand amqp/model · Quote", format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
