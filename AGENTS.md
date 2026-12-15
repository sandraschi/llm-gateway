# llm-gateway — Agent Guide

## Overview
Lightport-compatible AI provider gateway — 28 LLM providers through one OpenAI-compatible `/v1/chat/completions` endpoint. Standalone server or embeddable FastAPI router.

## Quick Start
```powershell
uv sync
uv run llm-gateway        # starts on http://127.0.0.1:10916
```

## Usage
```python
from openai import OpenAI
client = OpenAI(base_url="http://127.0.0.1:10916/v1", api_key="...")
client.default_headers["x-lightport-provider"] = "deepseek"
```

## Providers (28)
Local: Ollama, LM Studio, vLLM
Cloud: Anthropic, Anyscale, Azure, Bedrock, Cohere, DeepInfra, DeepSeek, Featherless, Fireworks, Gemini, Groq, Hyperbolic, Lepton, Mistral, Modal, Nebius, Novita, OpenAI, OpenRouter, Perplexity, Replicate, SambaNova, SiliconFlow, Together, xAI (Grok)

## Embedding
```python
from llm_gateway import gateway_router
app.include_router(gateway_router)
```


## Fleet rules: line endings and branches

- Line endings are LF only (UTF-8, no BOM); only `.bat` and `.cmd` keep CRLF. The repo's
  `.gitattributes` (`* text=auto eol=lf`) and `.editorconfig` enforce this; do not remove or
  loosen them. If a tool wrote CRLF, convert your own files back to LF before committing, and
  never commit a whole-file line-ending diff.
- One trunk: work on the default branch. Do not leave `agent/*`, feature or WIP branches behind.
  If a risky change needs isolation, use a short-lived branch or worktree, rebase it onto the
  trunk, merge it and delete it before you finish.
- Before pushing, `git fetch` and rebase onto the remote trunk. Never force-push the trunk.
- Full rules: `mcp-central-docs/templates/agent_kit/AGENTS.md` and
  `mcp-central-docs/standards/GIT_AND_GITHUB.md`.
