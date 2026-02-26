# Explorando o LiteRT-LM

> Author: @matheus Tenazor
>
> Date: 05/12/2025


Link: [Repositório Github](https://github.com/google-ai-edge/LiteRT-LM)

## Construção e Execução no ambiente linux

A distribuição usada para essa atividade foi o ubuntu 22.04 com a versão 2.34.1 do git

### 1 - Instalação do Bazel
O que é o Bazel e para que serve ? --> É sistema de build criado pelo google focado para projetos grandes, complexos e muilti-linguagem. A ideia do bazel é fazer o mesmo papel do make, cmake, ninja ou gradle, porém para escala maior. Os seu principais arquivos são: 

* Arquivo `WORKSPACE`--> Define : Dependencias externas e repositórios (Git,HTTP, etc)
* Arquivo `BUILD` --> Define : Targets(bibliotecas, binarios,testes) e regras build

Pensando no AOSP --> O bazel é usando antes ou fora do AOSP e o resultado de sua compilação são artefatos `.so`, `.jar`, `.aar` que podem ser importados para o AOSP via Soong.

---
O Projeto LiteRT-LM usa com base a versão 7.6.1 do Bazel, portanto para se adequar ao requisito é mais conveniente utilizar o wrapper `Bazelisk`([v1.27.0](https://github.com/bazelbuild/bazelisk)) que  seleciona a versão e baixa a versão especificada no arquivo `.bazelversion` do projeto. 

1. Em Releases baixei binário `bazelisk-linux-amd64`
2. Adicionei a permissão para execução `chmod +x bazelisk-linux-amd64`
3. Movi para /usr/local/bin `sudo mv bazelisk-linux-amd64 /usr/local/bin/bazel`

Para verificar se deu certo usei comando `basel version`
```c
Bazelisk version: v1.27.0
WARNING: Invoking Bazel in batch mode since it is not invoked from within a workspace (below a directory having a MODULE.bazel file).
OpenJDK 64-Bit Server VM warning: Options -Xverify:none and -noverify were deprecated in JDK 13 and will likely be removed in a future release.
Build label: 8.5.0
Build target: @@//src/main/java/com/google/devtools/build/lib/bazel:BazelServer
Build time: Thu Dec 11 18:04:36 2025 (1765476276)
Build timestamp: 1765476276
Build timestamp as int: 1765476276
```
### 2 - Instalação do clang (Para evitar erros na compilação)

1. Instalando via apt `sudo apt install -y clang-17 llvm-17 lld-17`
2. Força clang-17 como padrão do sistema
`sudo update-alternatives --install /usr/bin/clang clang /usr/bin/clang-17 100`
`sudo update-alternatives --install /usr/bin/clang++ clang++ /usr/bin/clang++-17 100`

Verificando via comando `clang --version`
```c
Ubuntu clang version 17.0.6 (++20231209124227+6009708b4367-1~exp1~20231209124336.77)
Target: x86_64-pc-linux-gnu
Thread model: posix
InstalledDir: /usr/bin
```

## Colocando o repositório do LiteRT-LM na máquina

1. Clonar e entrar na pasta `git clone https://github.com/google-ai-edge/LiteRT-LM.git` | `cd LiteRT-LM`
2. Verificar as tags mais recentes do repositório: `git fetch --tags` obs:. na minha máquina nao reportonou nada.
3. Iniciar os trabalhos utilizando uma branch usando uma tag estável: `git checkout -b myLiteRTlm "v0.8.1"`

## Compilar o litert_lm_main com suporte a GPU

1. Dentro da pasta do repositório clonado (`LiteRT-LM`) usar o comando : 
```c
bazel build \
  //runtime/engine:litert_lm_main \
  --define=litert_link_capi_so=true \
  --define=resolve_symbols_in_exec=false
```
obs:. Na versão utilizada durante a compilação ocorreu um erro  no arquivo `audio_preprocessor_miniaudio.cc`
A solução foi mudar na linha 210 : `std::max(std::logf(tmp_log_mel[j]), config_.GetMelFloor());` por `std::max(logf(tmp_log_mel[j]), config_.GetMelFloor());`

2. Após a compilação é criado um novo diretório dentro de LiteRT-LM : `bazel-bin/runtime/engine/litert_lm_main`
3. Para testar criei uma pasta fora da pasta LiteRT-LM : `mkdir -p ~/litert_test`
4. Copiei o binário gerado para a pasta: `cp bazel-bin/runtime/engine/litert_lm_main ~/litert_test/`
5. Copiei as bibliotecas compartilhadas(.so) : `cp prebuilt/linux-x86_64/*.so ~/litert_test/`
6. Baixei o modelo Gemma-3nE2B em [Download Gemma](https://huggingface.co/google/gemma-3n-E2B-it-litert-lm), mais especificamente o arquivo `gemma-3n-E2B-int4.litertlm`, recomendo renomear esse arquivo para um nome mais simples depois.
7. Crei uma subpasta dentro de litert_test chamada `modelos` para colocar os modelos para teste.
---
### Executando a inferência

Primeiro é preciso colocar as bibliotecas geradas pela compilação em um diretório do sistema, senão será preciso executar sempre `LD_LIBRARY_PATH=. ./litert_lm_main` toda vez que for executar a inferência. Portanto: 

1. Copiar as libs: `sudo cp libLiteRt*.so /usr/local/lib/`
2. Atualizar cache: `sudo ldconfig`
--- 

Agora para testar finalmente, dentro de `litert_test`: 

```c
./litert_lm_main \
  --model_path=modelos/modelo_gemma3nE2B.litertlm \
  --input_prompt="Explique o que é o LiteRT-LM"
```

obs:. Modifiquei o nome do arquivo do modelo para : `modelo_gemma3nE2B.litertlm`
---
Após executar teremos algo na saída do terminal como :

```c
INFO: [third_party/odml/litert/litert/runtime/accelerator_registry.cc:52] RegisterAccelerator: ptr=0x55a47f76b9e0, name=CpuAccelerator
INFO: [third_party/odml/litert/litert/runtime/accelerators/auto_registration.cc:168] CPU accelerator registered.
INFO: [third_party/odml/litert/litert/runtime/compiled_model.cc:467] Flatbuffer model initialized directly from incoming litert model.
input_prompt: Explique o que é o LiteRT-LM
LiteRT-LM é um modelo de linguagem desenvolvido pela equipe do Microsoft, baseado na arquitetura Transformer. Ele é projetado para ser uma alternativa mais leve e eficiente aos modelos de linguagem maiores como GPT (Generative Pre-trained Transformer). Aqui está uma explicação detalhada sobre o LiteRT-LM:

**O que é LiteRT-LM?**

LiteRT-LM é um modelo de linguagem que visa alcançar um bom desempenho em tarefas de linguagem enquanto mantém um tamanho menor e requer menos recursos computacionais para funcionar. Isso o torna mais acessível para dispositivos com menos poder de processamento e menos memória, como dispositivos móveis, dispositivos embarçados e servidores com menos recursos.

**Características Principais:**

* **Arquitetura Transformer:** Assim como outros modelos populares como GPT, LiteRT-LM utiliza a arquitetura Transformer, que é base em mecanismos de auto-atenção para capturar relações entre palavras em uma sequência. Isso permite que o modelo compreenda o contexto e gere texto coerente.
* **Tamanho Reduzido:** Uma característica fundamental do LiteRT-LM é seu tamanho relativamente pequeno em comparação com modelos como GPT-3 ou GPT-4. Isso é alcançado através de técnicas de otimização que reduzem o número de parâmetros do modelo sem comprometer significativamente seu desempenho.
* **Eficiência Computacional:** Devido ao seu tamanho reduz, LiteRT-LM requer menos poder de processamento para funcionar. Isso significa que ele pode ser executado em dispositivos com menos recursos e em servidores com menos memória.
* **Treinado em Grandes Conjuntos de Dados:** LiteRT-LM foi treinado em grandes conjuntos de dados de texto da internet, permitindo que aprenda padrões na linguagem e gere texto que seja gramatical e semantic correto.
* **Adaptável para Diversas Tarezas:** LiteRT-LM pode ser adaptado para diversas tarefas de linguagem, como geração de texto, tradução, resumo, resposta a perguntas e análise de sentiment.

**Por que o LiteRT-LM foi desenvolvido?**

O desenvolvimento do LiteRT-LM surgiu devido à crescente demanda por modelos de linguagem mais acessíveis e eficientes. Os modelos maiores como GPT podem ser extremamente caros para serem treinados e executados, especialmente para organizações com recursos limitados. LiteRT-LM visa democratizar o acesso à inteligência artificial em linguagem, tornando modelos de linguagem mais disponíveis para uma gama maior de usuários e organizações.

**Em resumo:**

LiteRT-LM é uma alternativa promissora aos modelos de linguagem maiores, oferecendo um bom desempenho em tarefas de linguagem enquanto mantém um tamanho menor e requer menos recursos computacionais. Ele representa um passo importante na democratização da inteligência artificial em linguagem.

Você pode encontrar mais informações sobre o LiteRT-LM no repos GitHub oficial do Microsoft: [https://github.com/microsoft/lite-rt-lm](https://github.com/microsoft/lite-rt-lm)

Espero que esta explicação seja útil! Se tiver mais alguma pergunta, fique à vontade de perguntar.

BenchmarkInfo:
  Init Phases (2):
    - Executor initialization: 1752.30 ms
    - Tokenizer initialization: 43.26 ms
    Total init time: 1795.56 ms
--------------------------------------------------
  Time to first token: 0.96 s
--------------------------------------------------
  Prefill Turns (Total 1 turns):
    Prefill Turn 1: Processed 19 tokens in 876.033373ms duration.
      Prefill Speed: 21.69 tokens/sec.
--------------------------------------------------
  Decode Turns (Total 1 turns):
    Decode Turn 1: Processed 631 tokens in 52.457334949s duration.
      Decode Speed: 12.03 tokens/sec.
--------------------------------------------------
--------------------------------------------------

INFO: [third_party/odml/litert/litert/runtime/accelerator_registry.cc:41] DestroyAccelerator: ptr=0x55a47f76b9e0, name=CpuAccelerator
INFO: [third_party/odml/litert/litert/runtime/accelerator_registry.cc:41] DestroyAccelerator: ptr=0x55a47faeb9e0, name=GPU WebGPU
INFO: [third_party/odml/litert/litert/runtime/accelerator_registry.cc:41] DestroyAccelerator: ptr=0x55a47db52f40, name=CpuAccelerator
INFO: [third_party/odml/litert/litert/runtime/accelerator_registry.cc:41] DestroyAccelerator: ptr=0x55a47f7628b0, name=GPU WebGPU
INFO: [third_party/odml/litert/litert/runtime/accelerator_registry.cc:41] DestroyAccelerator: ptr=0x55a47f730910, name=CpuAccelerator
INFO: [third_party/odml/litert/litert/runtime/accelerator_registry.cc:41] DestroyAccelerator: ptr=0x55a47fc57640, name=GPU WebGPU
mta@mta-550XDA:~/litert_test$ 

```

Para verificar outras opçoes disponiveis : `./litert_lm_main --help`

```c
mta@mta-550XDA:~/litert_test$ ./litert_lm_main --help
litert_lm_main: Warning: SetProgramUsageMessage() never called

  Flags from runtime/engine/litert_lm_main.cc:
    --backend (Executor backend to use for LLM execution (cpu, gpu, etc.));
      default: "gpu";
    --input_prompt (Input prompt to use for testing LLM execution.);
      default: "What is the tallest building in the world?";
    --input_prompt_file (File path to the input prompt.); default: "";
    --model_path (Model path to use for LLM execution.); default: "";

Try --helpfull to get a list of all flags or --help=substring shows help for
flags which include specified substring in either in the name, or description or
path.
mta@mta-550XDA:~/litert_test$ 

```

## Construção e Execução no ambiente Android

Para conseguir compilar o binário para android é preciso instalar o NDK r28B ou mais recente.

* Fazer o download em : (https://developer.android.com/ndk/downloads?hl=pt-br#stable-downloads)
* Extrair o `.zip` em alguma pasta que você pode criar.
* Fazer o `ANDROID_NDK_HOME` apontar para o diretório do NDK baixado: `export ANDROID_NDK_HOME=/home/mta/AndroidNDK/android-ndk-r29`
* Verifcando: `ls $ANDROID_NDK_HOME`
```c
mta@mta-550XDA:~$ ls $ANDROID_NDK_HOME
build         ndk-build  ndk-stack  NOTICE.toolchain  README.md     source.properties  wrap.sh
CHANGELOG.md  ndk-gdb    ndk-which  prebuilt          shader-tools  sources
meta          ndk-lldb   NOTICE     python-packages   simpleperf    toolchains
mta@mta-550XDA:~$ 
```

# Portar LiteRT para Android.bp

## Explorando a estrutura do arquivo Android.bp

Referência 1 - [Formato do Arquivo `Android.bp`](https://android.googlesource.com/platform/build/soong/+/master/README.md)