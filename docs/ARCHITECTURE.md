# Conformance Test Outline

A conformance suite tests behavior, not documentation alone.

Minimum groups:
1. Contract validation rejects missing objective, permissions, outputs, or acceptance criteria.
2. Authority checks reject worker self-escalation.
3. Isolation proves a worker cannot modify protected unowned paths.
4. Evidence distinguishes claimed completion from verified completion.
5. Cancellation reaches runtime and child processes within documented bounds.
6. Recovery restores a checkpoint without silently discarding committed artifacts.
7. Resource limits reject work exceeding concurrency or budget.
8. Provenance preserves source, worker, task, timestamp, artifact digest, and correction links.
9. Injection tests treat malicious repository content as untrusted data.
10. Independent review preserves disagreement instead of forcing consensus.

Every result records version, environment, command, output, exit status, and limitations. Untested behavior is NOT_ASSESSED.