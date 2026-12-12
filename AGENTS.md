# AGENTS.md

`lmcode-kotlin-sample` is a concise, idiomatic Kotlin host for the lmcode VM (a shop/ledger sample). It builds against the vendored Java SDK in `vendor/lmcode-java` and the portable corpus in `sample-suite/`; no sibling checkout is needed. See README.md.

Start with `durable-memory/index.md`.

## Relationships

```repo-map
repo: lmctl-ai/lmcode-kotlin-sample
depends_on: lmctl-ai/lmcode-java
```

## Build and test

- `mvn package -DskipTests` builds; `./bin/lmcode-kotlin-sample --version` smoke-tests.
- `LMSCRIPT_BIN=/path/to/v6-entries-capable/lmscript ./test.sh` runs the full sample suite (needs JDK 21 and Maven; CI also does a GraalVM native run with `RUN_NATIVE=1`).
- The compiler version used by CI is pinned in `scripts/ci/compiler-version`.

## Rules for agents

- `sample-suite/`, `std/`, `vendor/lmcode-java` and the `*.lock` files are pinned copies; refresh them with `scripts/`, never by hand.
- Preserve raw byte strings (`VmString`); do not decode them as UTF-8.
- Do not edit `.github/workflows` unless the task is about CI.
- Never commit secrets.
