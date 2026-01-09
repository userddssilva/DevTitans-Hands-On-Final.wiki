# Explorando o LiteRT-LM

Link: [Repositório Github](https://github.com/google-ai-edge/LiteRT-LM)

## Construção e Execução no ambiente linux

A distribuição usada para essa atividade foi o ubuntu 22.04 com a versão do git 2.34.1

### 1 - Instalação do Bazel
O que é o Bazel e para que serve ? --> É sistema de build criado pelo google focado para projetos grandes, complexos e muilti-linguagem. A ideia do bazel é fazer o mesmo papel do make, cmake, ninja ou gradle, porém para escala maior. 

* Arquivo `WORKSPACE`--> define : Dependencias externas e repositórios (Git,HTTP, etc)
* Arquivo `BUILD` --> define : targets(bibliotecas, binarios,testes) e regras build
