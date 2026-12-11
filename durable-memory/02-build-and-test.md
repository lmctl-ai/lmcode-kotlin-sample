# Build and test

Summary: how to build, run and test the sample.

1. `mvn package -DskipTests`.
2. Provide a v6-entries-capable compiler: `npm install @lmctl-ai/lmctl@<version from scripts/ci/compiler-version>` and set `LMSCRIPT_BIN`.
3. `./test.sh` runs `lmscript test.lms`; `RUN_NATIVE=1` additionally exercises the GraalVM native image (CI only, JDK 21 GraalVM).
4. Exit codes of the host: 0 success, 2 CLI usage, 3 VM/load, 4 application failure.
