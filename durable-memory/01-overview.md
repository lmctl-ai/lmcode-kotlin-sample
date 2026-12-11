# Overview

Summary: what the Kotlin sample is and where things live.

A Kotlin host for the lmcode VM: `Shop.kt` (domain model), `Protocol.kt` and `Main.kt` under `src/main/kotlin/io/lmctl/lmcode/sample/`. The Java SDK is vendored in `vendor/lmcode-java`; the portable contract, schema and pinned `.dslb` corpus are in `sample-suite/` (start with `CONTRACT.md`). `test.lms` drives the whole suite. The `pom.xml` mixes Kotlin and the vendored Java sources without network dependencies.
