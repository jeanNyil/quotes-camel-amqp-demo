---
name: gortex-amqp-producer-quotesrequestapiroute
description: "Work in the amqp/producer · QuotesRequestApiRoute area — 5 symbols across 1 files (91% cohesion)"
---

# amqp/producer · QuotesRequestApiRoute

5 symbols | 1 files | 91% cohesion

## When to Use

Use this skill when working on files in:
- `quotes-producer/src/main/java/org/acme/amqp/producer/QuotesRequestApiRoute.java`

## Key Files

| File | Symbols |
|------|---------|
| `quotes-producer/src/main/java/org/acme/amqp/producer/QuotesRequestApiRoute.java` | getDataFromCamelRoute, QuotesRequestApiRoute, camelReactiveStreamsService, Outgoing, configure |

## Entry Points

- `quotes-producer/src/main/java/org/acme/amqp/producer/QuotesRequestApiRoute.java::QuotesRequestApiRoute.configure`
- `quotes-producer/src/main/java/org/acme/amqp/producer/QuotesRequestApiRoute.java::QuotesRequestApiRoute.getDataFromCamelRoute`

## How to Explore

```
analyze(operation:"communities", id:"community-7")
explore(operation:"context", task:"understand amqp/producer · QuotesRequestApiRoute", format:"gcx")
relations(operation:"usages", target:{symbol:"quotes-producer/src/main/java/org/acme/amqp/producer/QuotesRequestApiRoute.java::QuotesRequestApiRoute.configure"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
