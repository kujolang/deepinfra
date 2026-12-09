# DeepInfra repository hardening follow-up

Reviewed default branch `main` at `dfa4f0c78bbd6327efebde41427945d942e3adba`. The response fix is `c0a63612873a0a59b4304370be20151af9a34580`. The [previous audit](repository-hardening-2026-11-26.md) covers the implementation before the immutable SDK pin changed. This pass reviewed the native and driver sources, tests, release scripts, manifests, and public documentation with the current pin.

| Priority | Finding | Fix |
| --- | --- | --- |
| P1 | The native client redacted the serialized HTTP body before it parsed JSON. A bearer value coinciding with an unquoted JSON literal could turn a valid reply into a malformed response. | Redact JSON string tokens while preserving literals and formatting, and retain text redaction for non-JSON diagnostics. Check normal JSON, JSON with a reflected credential and independent boolean, and a text error. |
| P2 | The README stated two minimum versions and omitted how the SDK driver imports resolve in a source checkout. | Match the minimum in the package manifest and document the pinned SDK module path required for the offline gate. |

The native client is synchronous and has no local persistence, retry loop, worker, shared cache, or shell execution. The transport receives a timeout and disables redirects. Native JSON and SSE are buffered in memory. The prior SSE benchmark is relevant to the unchanged parser. This pass did not measure response parsing overhead or peak memory. The driver forwards model messages, reasoning controls, and tool fields to the shared SDK and preserves provider outputs. There are no prompts, standalone MCP schemas, or local generation steps. The checkout has no CI workflow. The release-quality script covers both native and driver behavior using injected transports. The SDK is the only external package and is pinned at `f3126dded28102f40d0ddecd50a559105c66f905` in Kennel.

With Kujo 1.10.0 and `KUJO_MODULE_PATH` pointing to an archive of the pinned SDK's source, `bash scripts/release_quality_gate.sh` passed 10 baseline tests. The boolean regression failed in the baseline. The gate passed 13 tests after the fix. `kujo test-run tests/installed_consumer_smoke.kujo` passed against the source checkout, as did `git diff --check`. The previous audit records the published tag installation result. This follow-up did not retest against live DeepInfra, republish a tag, or retest older Kujo releases. Public imports, the HTTP response envelope, and payload shapes remain supported.

## Native transport result verification

Reviewed this boundary on `main` at `8a3c83628e303d9df68a83fc8815e73c38cd2263`. When a native transport returned a plain dictionary, Kujo did not enter the named fallback arm of the Result match. The public method returned no usable failure envelope and the fixture failed when it tried to read the result. The request boundary now checks for a Result before matching and uses its established failure shape.

The added test failed with an invalid index operation before the change. The offline release gate passed 14 tests afterward on Kujo 1.10.0 with the SDK source at the manifest pin. `git diff --check` passed. No live calls or performance measurements were needed for this error-path correction.
