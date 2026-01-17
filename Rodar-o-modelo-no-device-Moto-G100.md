## RouteLLM

### Resumo do README do LiteRT-LM

O repositório LiteRT-LM é uma biblioteca C++ para rodar modelos de linguagem (LLMs) de forma eficiente em dispositivos "edge" (celular, desktop, embarcados), construindo em cima do LiteRT (runtime on-device do Google). README: google-ai-edge/LiteRT-LM

#### O que é / proposta

LLM "no mundo real" é um pipeline (tokenizer, modelo de texto, às vezes visão/áudio, pós-processamento etc.), não só um único modelo.

O LiteRT-LM fornece:

- **API em C++** para execução eficiente
- **Cross-platform** (C++ portátil)
- **Flexibilidade** para customizar pipelines/recursos
- **Aceleração de hardware** (CPU/GPU e, em alguns casos, NPU)

#### Status

**Early Preview** (ainda não é "full release").

#### Novidades (do próprio README)

- **Nov/2025 (v0.8.0)**: suporte a GPU desktop, CLI simples para desktop, multimodal (visão e áudio quando o modelo suporta), API Kotlin (Android e JVM), Conversation API, e function calling (tool use).
- **Jun/2025 (v0.7.0)**: Gemma com suporte a NPU (Qualcomm/MediaTek) — mas NPU só via Early Access Program.
- **Jun/2025 (v0.6.1)**: primeira prévia pública do framework.

#### Backends e plataformas suportadas

Tabela do README:

- **Android**: CPU ✅ / GPU ✅ / NPU ✅
- **macOS, Windows, Linux**: CPU ✅ / GPU ✅ / NPU –
- **Embedded**: CPU ✅ / GPU – / NPU –

#### Modelos suportados (formato .litertlm)

O runtime foi desenhado para modelos no formato `.litertlm`. Exemplos listados:

- Gemma3-1B (4-bit per-channel, ctx 4096)
- Gemma-3n-E2B / E4B (4-bit per-channel, ctx 4096)
- phi-4-mini, qwen2.5-1.5b (8-bit per-channel, ctx 4096)
- FunctionGemma-270M (base) + demo TinyGarden-270M

Também há uma tabela com benchmarks (prefill/decode tokens/sec) em vários devices.

#### Como "testar rápido" (Quick Start)

##### 1) CLI de desktop: lit

Você baixa o binário `lit` (há builds para Mac ARM64, Linux x86_64/ARM64, Windows x86_64) e usa comandos como:

```bash
lit list --show_all
lit pull gemma3-1b --hf_token="**your huggingface token**"
lit run gemma3-1b [--backend=<cpu|gpu>]