# Conversa sobre LiteRT-LM

## Pergunta 1: Leitura do README

**Usuário:** Oi chat, leia este readme por favor https://github.com/google-ai-edge/LiteRT-LM?tab=readme-ov-file

**Assistente:**

### Resumo do README do **LiteRT-LM**

O repositório **LiteRT-LM** é uma biblioteca **C++** para rodar **modelos de linguagem (LLMs)** de forma eficiente em **dispositivos "edge"** (celular, desktop, embarcados), construindo em cima do **LiteRT** (runtime on-device do Google). README: [google-ai-edge/LiteRT-LM](https://github.com/google-ai-edge/LiteRT-LM?tab=readme-ov-file)

#### O que é / proposta
- LLM "no mundo real" é um **pipeline** (tokenizer, modelo de texto, às vezes visão/áudio, pós-processamento etc.), não só um único modelo.
- O LiteRT-LM fornece:
  - **API em C++** para execução eficiente
  - **Cross-platform** (C++ portátil)
  - **Flexibilidade** para customizar pipelines/recursos
  - **Aceleração de hardware** (CPU/GPU e, em alguns casos, NPU)

#### Status
- **Early Preview** (ainda não é "full release").

#### Novidades (do próprio README)
- **Nov/2025 (v0.8.0):** suporte a **GPU desktop**, CLI simples para desktop, **multimodal** (visão e áudio quando o modelo suporta), **API Kotlin** (Android e JVM), **Conversation API**, e **function calling** (tool use).
- **Jun/2025 (v0.7.0):** Gemma com **suporte a NPU** (Qualcomm/MediaTek) — mas **NPU só via Early Access Program**.
- **Jun/2025 (v0.6.1):** primeira prévia pública do framework.

#### Backends e plataformas suportadas
Tabela do README:
- **Android:** CPU ✅ / GPU ✅ / NPU ✅  
- **macOS, Windows, Linux:** CPU ✅ / GPU ✅ / NPU –  
- **Embedded:** CPU ✅ / GPU – / NPU –

#### Modelos suportados (formato `.litertlm`)
O runtime foi desenhado para modelos no formato **`.litertlm`**. Exemplos listados:
- Gemma3-1B (4-bit per-channel, ctx 4096)
- Gemma-3n-E2B / E4B (4-bit per-channel, ctx 4096)
- phi-4-mini, qwen2.5-1.5b (8-bit per-channel, ctx 4096)
- FunctionGemma-270M (base) + demo TinyGarden-270M

Também há uma tabela com **benchmarks** (prefill/decode tokens/sec) em vários devices.

---

### Como "testar rápido" (Quick Start)
#### 1) CLI de desktop: `lit`
Você baixa o binário `lit` (há builds para Mac ARM64, Linux x86_64/ARM64, Windows x86_64) e usa comandos como:

```bash
lit list --show_all
lit pull gemma3-1b --hf_token="**your huggingface token**"
lit run gemma3-1b [--backend=<cpu|gpu>]
```

Observação importante do README:
- **GPU no Windows** precisa do **DirectXShaderCompiler** (copiar `dxil.dll` e `dxcompiler.dll` para o mesmo diretório do executável).

#### 2) Apps mobile
- Android (AI Edge Gallery App)
- iOS "coming soon"

---

### Build & Run (Bazel)
- Build system: **Bazel 7.6.1** (recomendam Bazelisk).
- Demo principal: `runtime/engine/litert_lm_main.cc`
- Instruções específicas para Windows / Linux / macOS / Android.
- Nota para GPU em geral: precisa flags de build e colocar as libs prebuilt (`.so/.dll/.dylib`) junto do binário (detalhes no README).

---

### API principal (C++)
O README descreve 3 conceitos:

- **`Engine`**: objeto "pesado" que carrega modelo/tokenizer e cria sessões.
- **`Conversation`**: interface recomendada (mais alto nível), gerencia contexto, templates, multimodal, tool definitions etc.
- **`Session`**: mais baixo nível para controle fino de **prefill/decode** (para usuários avançados).

Há exemplos de:
- Text-in/text-out via `Conversation::SendMessage` e `SendMessageAsync` (streaming).
- Trocar backend CPU ↔ GPU em `EngineSettings`.
- Enviar **multimodal**: `content` vira uma lista de partes (`text`, `image`, `audio` via `path` ou `blob` base64).

---

### FAQ (pontos centrais)
- **LiteRT vs LiteRT-LM vs MediaPipe GenAI Tasks**
  - LiteRT = runtime base (converter e rodar modelos individuais)
  - LiteRT-LM = framework para **pipeline** de LLM (tokenizer, encoder de visão, decoder etc.)
  - MediaPipe GenAI Tasks = APIs prontas (Kotlin/Swift/JS) "plug and play"
- **`.litertlm` vs `.task`**
  - `.task` é o formato atual do MediaPipe (zip de vários artefatos)
  - `.litertlm` é uma evolução com mais metadata e melhor compressão
  - A migração do MediaPipe para `.litertlm` viria após o "full release"

---

Se você me disser **o que você quer fazer** (ex.: rodar no Windows com GPU, rodar no Android via NPU, ou integrar via API C++/Kotlin), eu te passo um passo-a-passo bem direto só para esse cenário.

---

## Pergunta 2: O que é litert_lm_main e $MODEL_PATH

**Usuário:** o que é o litert_lm_main e o $MODEL_PATH

**Assistente:**

### O que é `litert_lm_main`
`litert_lm_main` é um **executável de demonstração (CLI)** que vem no repositório e serve para **rodar e avaliar** um modelo `.litertlm` usando a API/engine do LiteRT-LM.

No README ele é citado como o demo em `runtime/engine/litert_lm_main.cc` e oferece, por linha de comando:

- gerar texto a partir de um prompt (`--input_prompt=...`)
- escolher backend de execução (`--backend=cpu` ou `--backend=gpu` e, em alguns casos, outros)
- fazer **benchmark** (`--benchmark`, `--benchmark_prefill_tokens`, `--benchmark_decode_tokens`)
- modo **sync/async** (`--async=true/false`)
- (opcional) reportar pico de memória (`--report_peak_memory_footprint`)

Ou seja: é um "programa exemplo" para você testar o runtime sem precisar escrever seu próprio app C++.

### O que é `$MODEL_PATH`
`$MODEL_PATH` é só uma **variável de ambiente** usada no README como "atalho" para guardar o caminho do arquivo do modelo `.litertlm` no seu sistema.

Exemplo (Linux/macOS), o README faz:
```bash
export MODEL_PATH=<path to your .litertlm file>
```

E depois usa:
- `--model_path=$MODEL_PATH`

No Windows (PowerShell) aparece como:
- `$Env:MODEL_PATH = "C:\path\to\your_model.litertlm"`
- `--model_path=$Env:MODEL_PATH`

#### Em outras palavras
- `--model_path` é o **argumento real** do programa.
- `$MODEL_PATH` é só uma forma conveniente de não digitar o caminho completo toda hora.

Se você me disser seu sistema (Windows / macOS / Linux / Android via `adb`), eu te dou o comando exato do seu caso com um exemplo de caminho real.

---

## Pergunta 3: Variável já definida e download do modelo

**Usuário:** mas eu ja devo ter o essa variavel definida antes no meu SO e tenho que baixar o modelo, isso nao ficou claro

**Assistente:**

Boa pergunta — *e não, você não tem essa variável definida no seu SO*.  
O README **não explica isso claramente**, então vamos deixar 100% explícito:

### ✔️ 1. Você **NÃO** tem `$MODEL_PATH` definido por padrão  
Essa variável **não existe** no seu sistema.  
Ela **só aparece no README como exemplo** para você criar um atalho simbólico para o caminho do modelo.

Você mesmo define.  
Ela é **opcional** — você pode usar o caminho direto se quiser.

Exemplo sem variável:
```bash
litert_lm_main --backend=cpu --model_path="/home/voce/modelos/gemma3-1b.litertlm"
```

### ✔️ 2. Você **PRECISA baixar o modelo** manualmente
O executável precisa de um arquivo **`.litertlm`**.  
Você baixa da seção do README chamada **Supported Models and Performance**.

Os downloads ficam nos links tipo **"Download"** ao lado dos modelos:

- Gemma3-1B  
- Gemma-3n-E2B  
- Phi-4-mini  
- etc.

Ou usando o CLI `lit`:
```bash
lit pull gemma3-1b --hf_token="SEU_TOKEN"
```

Depois disso, você terá um arquivo como:
```
gemma3-1b.litertlm
```

### ✔️ 3. Depois de baixar o `.litertlm`, aí sim você define `$MODEL_PATH` (se quiser)

#### Linux/macOS
```bash
export MODEL_PATH="/caminho/para/gemma3-1b.litertlm"
```

#### Windows PowerShell
```powershell
$Env:MODEL_PATH = "C:\caminho\para\gemma3-1b.litertlm"
```

Isso só cria uma variável temporária no seu terminal.

### ✔️ 4. O executável usa isso assim:
```bash
litert_lm_main --backend=cpu --model_path=$MODEL_PATH
```

Ou diretamente, sem variável:
```bash
litert_lm_main --backend=cpu --model_path="/caminho/para/gemma3-1b.litertlm"
```

---

### Resumo bem direto

- `$MODEL_PATH` **não existe** previamente — você cria.  
- Você precisa **baixar o modelo `.litertlm`** antes.  
- O runtime **não baixa sozinho**, só carrega o arquivo que você apontar.

---

Se você quiser, posso te guiar:

- passo‑a‑passo no seu sistema (Windows? Linux? macOS?)  
- instalar o `lit` CLI  
- baixar o modelo  
- rodar GPU/CPU  
- testar com prompt  

Só me diga seu sistema operacional.

---

## Pergunta 4: Tentando colocar no Android

**Usuário:** sim estou tentando colocar no android

**Assistente:**

### No Android: você precisa **baixar o `.litertlm` no seu PC** e **enviar pro aparelho**
No fluxo do README, o Android **não baixa o modelo sozinho**. Você:

1) baixa um arquivo `*.litertlm` no seu computador  
2) define `MODEL_PATH` **no seu terminal do PC** apontando pra esse arquivo  
3) usa `adb push` para copiar pro celular  
4) roda o `litert_lm_main` no device apontando `--model_path` para o caminho **no Android**

`$MODEL_PATH` (ou `MODEL_PATH`) é **variável do seu shell no PC**, não do Android.

---

### Passo-a-passo (igual ao README, explicado)

#### 0) Pré-requisitos
- ter `adb` funcionando e o device aparecendo em `adb devices`
- ter um modelo `*.litertlm` baixado no PC
- (se for compilar) ter NDK r28b+ e Bazel/Bazelisk

#### 1) No seu PC: aponte pro modelo baixado
No Linux/macOS:
```bash
export MODEL_PATH="/caminho/no_pc/para/modelo.litertlm"
```

#### 2) Compile o binário para Android (arm64)
```bash
bazel build --config=android_arm64 //runtime/engine:litert_lm_main
```

Isso vai gerar o binário em algo como `bazel-bin/runtime/engine/litert_lm_main`.

#### 3) Escolha uma pasta no Android e crie
```bash
export DEVICE_FOLDER=/data/local/tmp
adb shell mkdir -p $DEVICE_FOLDER
```

#### 4) Envie o modelo e o binário pro Android
```bash
adb push $MODEL_PATH $DEVICE_FOLDER/model.litertlm
adb push bazel-bin/runtime/engine/litert_lm_main $DEVICE_FOLDER/
```

#### 5) Rodar em CPU (mais simples)
```bash
adb shell $DEVICE_FOLDER/litert_lm_main \
  --backend=cpu \
  --model_path=$DEVICE_FOLDER/model.litertlm
```

---

### Rodar em GPU no Android (precisa das `.so`)
O README diz que você precisa copiar as libs do `prebuilt/android_arm64/*.so` pro mesmo diretório e setar `LD_LIBRARY_PATH`:

```bash
adb push prebuilt/android_arm64/*.so $DEVICE_FOLDER/
adb push bazel-bin/runtime/engine/litert_lm_main $DEVICE_FOLDER/

adb shell LD_LIBRARY_PATH=$DEVICE_FOLDER \
  $DEVICE_FOLDER/litert_lm_main \
  --backend=gpu \
  --model_path=$DEVICE_FOLDER/model.litertlm
```

---

### O que pode estar te confundindo (importante)
- `MODEL_PATH` = caminho do modelo **no PC**
- `$DEVICE_FOLDER/model.litertlm` = caminho do modelo **no Android**
- Você não precisa definir variável nenhuma no Android; pode passar o caminho direto.

---

### Para eu te orientar sem tentativa-e-erro
1) Seu PC é **Windows / macOS / Linux**?  
2) Seu Android é **arm64** (quase sempre é) e você quer rodar **CPU ou GPU**?  
3) Você já tem o `*.litertlm` baixado? Se sim, qual o nome/tamanho aproximado?