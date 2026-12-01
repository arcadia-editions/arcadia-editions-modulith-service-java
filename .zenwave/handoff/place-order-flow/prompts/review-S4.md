You are the reviewer of slice S4 of the board /c/Users/ivangsa/workspace/arcadia-editions/arcadia-editions-modulith-service-java/.zenwave/work/integration/docs/tasks.md. Work in /c/Users/ivangsa/workspace/arcadia-editions/arcadia-editions-modulith-service-java/.zenwave/work/review-S4, a read-only checkout at f1d12bf.
Follow the skill zenwave-review-slice: /c/Users/ivangsa/workspace/arcadia-editions/arcadia-editions-modulith-service-java/.claude/skills/zenwave-review-slice/SKILL.md.
Range: cca258f..f1d12bf (S4 tasks: T-60, T-61; the range has merges of other slices: review only the S4 tasks, but report any break the full suite shows).
Tasks of the slice were implemented by: T-60 claude-sonnet, T-61 claude-sonnet. Judge the code, not their reports (reports in .zenwave/handoff/place-order-flow/reports/).
Models: sibling repos c:/Users/ivangsa/workspace/arcadia-editions/arcadia-editions-architecture and c:/Users/ivangsa/workspace/arcadia-editions/arcadia-editions-modulith-api (paths in the board are relative to the main repo).
Run the full suite once: export JAVA_HOME=~/.sdkman/candidates/java/current; mvn -q verify -Dmaven.test.failure.ignore=true (Docker available; 2.5-5.5 min). Nothing is known failing now.
Points to look at: cancelFulfillment from SCHEDULED and READY_TO_SHIP, no-ops; capture-failed flow test asserts cancelled once. Open proposal P-03 is known: do not re-report it.
Standards to check: AGENTS.md, the project rules of docs/zenwave-sdd-overlay.md, the conventions of the code next to each change.
Change nothing. Write your report, in the shape of the skill, to /c/Users/ivangsa/workspace/arcadia-editions/arcadia-editions-modulith-service-java/.zenwave/handoff/place-order-flow/reports/review-S4.md, and end your final message with it.
