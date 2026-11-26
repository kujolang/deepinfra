# DeepInfra provider hardening

Reviewed `main` from `70b914e091355d79f0bc58879c1c909682895ea6`. Verified implementation at `d6ea25e438abdbe289a7b723999051a46b69f0ed`. DeepInfra provides native JSON chat, model discovery, and model inference, plus a driver for AI SDK Provider Contract v1. The immutable SDK dependency remains `v1.1.0`.

The review covered native HTTP and credential handling, public entrypoints, the driver hooks, reasoning and tool controls, stream parsing, usage, fixture privacy, packaging, and distribution. The provider has no persistent state, background queue, subprocesses in its runtime, or MCP tools. Five existing tests passed on the baseline. Five new contract cases failed on the baseline and passed after the fixes.

| Priority | Finding | Fix |
| --- | --- | --- |
| P0 | Model discovery bypassed native validation and inference used a parent path segment in the request URL. | Validate HTTPS and bearer values on every native request, disable redirects, build canonical inference paths, and retain the model-list Result contract. |
| P0 | A malformed successful response could be accepted, and response fields could retain a credential. | Reject unexpected status and transport types, require a JSON object from successful chat and inference, and scrub configured bearer values from native response fields and errors. |
| P0 | The SDK driver dropped tool message metadata and provider-specific options. Streaming omitted tool calls, usage, and terminal reason. | Preserve prepared messages and reasoning controls, use the SDK's standard chat and stream normalizers, and retain native reasoning evidence. |
| P1 | SSE parsing repeatedly concatenated the complete stream and interpreted each data line as a separate JSON event. | Join chunks once, handle CRLF and multiline event frames, terminate at `[DONE]`, and use one pre-sized collection for decoded events. |
| P2 | The clean install script used an older tag than the README. | Default to the documented `v0.1.1` and verify install, reinstall, and validation against that tag. |

The native client uses the official OpenAI-compatible chat base and the separate model inference route. A custom HTTPS base retains the same sibling inference route layout. Existing exports, Result shapes, provider ID, and protocol stay supported. The updated branch requires Kujo 1.5.0. Kujo 1.2.0 and 1.4.0 pass native cases but drop the raw streamed choice in the expanded SDK fixture. [DeepInfra API reference](https://docs.deepinfra.com/api-reference/introduction) [Native API](https://docs.deepinfra.com/apis/deepinfra-native)

Seven alternating offline runs on Intel macOS used 4,000 fixed SSE events under published Kujo 1.5.0. Median internal parse time changed from 2,228.309 ms to 94.674 ms. Sample ranges were 1,779.276–3,903.482 ms and 87.253–97.160 ms. Event counts and output digests matched in every pair. Peak memory and token usage were unmeasured.

Ten deterministic checks passed with `bash scripts/release_quality_gate.sh` on Kujo 1.5.0 and 1.10.0 using the pinned SDK and on Kujo 1.10.0 using the current SDK. A clean source archive passed the suite and emitted identical public-consumer output in the VM and interpreter. `bash scripts/verify_installed_package.sh` passed with the official v0.1.1 tag and both Kennel installs. All traffic fixtures used injected transports. Shared SDK redaction across all driver error envelopes belongs to the SDK repository.
