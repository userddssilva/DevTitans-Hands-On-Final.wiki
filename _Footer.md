# Explorando o LiteRT-LM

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

## Compilar o litert_lm_main com suporte a GPU
