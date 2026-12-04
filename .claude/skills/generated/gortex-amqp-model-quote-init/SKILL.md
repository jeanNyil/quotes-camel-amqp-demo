---
name: gortex-amqp-model-quote-init
description: "Work in the amqp/model · Quote.<init> area — 3 symbols across 1 files (80% cohesion)"
---

# amqp/model · Quote.<init>

3 symbols | 1 files | 80% cohesion

## When to Use

Use this skill when working on files in:
- `quotes-processor/src/main/java/org/acme/amqp/model/Quote.java`

## Key Files

| File | Symbols |
|------|---------|
| `quotes-processor/src/main/java/org/acme/amqp/model/Quote.java` | Quote.<init>, id, price |

## How to Explore

```
analyze(operation:"communities", id:"community-3")
explore(operation:"context", task:"understand amqp/model · Quote.<init>", format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
