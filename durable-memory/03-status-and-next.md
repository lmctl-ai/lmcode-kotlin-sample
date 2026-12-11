# Status and next

Summary: current state and follow-ups.

- Targets lmcode bytecode v6 (rule entries); the vendored SDK refuses v5 files.
- CI runs on five OS/arch targets plus a release workflow.
- Next: re-sync the vendored SDK and corpus when the compiler or bytecode version moves, and bump `scripts/ci/compiler-version`.
