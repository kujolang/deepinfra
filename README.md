# Kujo DeepInfra Provider

[![Version](https://img.shields.io/badge/version-0.2.0-black)](https://github.com/kujolang/deepinfra/releases/tag/v0.2.0)
[![License](https://img.shields.io/badge/license-MIT-lightgrey)](LICENSE)
[![built with Kujo](https://img.shields.io/badge/built%20with-Kujo-white.svg)](https://github.com/kujolang/kujo)

DeepInfra OpenAI-compatible chat plus native model inference for Kujo 1.6.0 or later.

## Install

Verified offline with Kujo 1.11.0 and Kennel 1.2.1. The package pins AI SDK commit f3126dded28102f40d0ddecd50a559105c66f905. This commit is newer than AI SDK v1.2.0. The offline gate also passed with AI SDK v1.2.0.

```bash
kujo run /path/to/kennel/kennel.kujo \
  -- add github:kujolang/deepinfra@v0.2.0 \
  --alias deepinfra
kujo run /path/to/kennel/kennel.kujo -- install
export DEEPINFRA_TOKEN=your-token
```

## 30-second quick start

```kujo
from deepinfra import create_client, client_chat

client := create_client({})
request := {
    "model": "deepseek-ai/DeepSeek-V3",
    "messages": [
        {
            "role": "user",
            "content": "Hello from Kujo!"
        }
    ]
}

result := client_chat(client, request)

print(result["data"]["choices"][0]["message"]["content"])
```

## Native API

The native layer preserves compatible chat, tools, reasoning, structured output, model listing, and native `/v1/inference/{model}` JSON responses. Pass a model name or `publisher/model` to `client_inference`. The inference route is a sibling of the configured chat base path.

## AI SDK integration

`deepinfra_provider({"model": "deepseek-ai/DeepSeek-V3"})` supplies normalized chat and streaming semantics. Use the native client for image, speech, reranking, and other model tasks.

## Authentication and security

Set `DEEPINFRA_TOKEN`. Native requests require HTTPS and decline redirects. Native replies scrub the configured bearer value from diagnostics and response fields.

## Testing and documentation

```bash
bash scripts/release_quality_gate.sh
bash scripts/verify_installed_package.sh
```

The release gate uses deterministic fixtures. When running it directly from a source checkout, set `KUJO_MODULE_PATH` to the AI SDK checkout at the commit pinned in `kennel.toml`. The installed-package smoke downloads the release through Kennel. See [docs/](docs/) for implementation and Contract v1 evidence.
