# Tutorial: Como instalar o Bazelisk no Linux

> Author: @Dayvson Silva
>
> Date: 29/01/2026

O **Bazelisk** é um “wrapper” do Bazel que baixa e usa automaticamente a versão correta do Bazel (com base no seu projeto). No Linux, a forma mais comum é baixar o binário e colocá-lo no `PATH`.

## Opção 1) Instalar via binário (recomendado)

### 1. Baixar o Bazelisk
Escolha o arquivo correto para a sua arquitetura:

- **x86_64 (Intel/AMD 64-bit)**: `bazelisk-linux-amd64`
- **ARM64 (aarch64)**: `bazelisk-linux-arm64`

### 2. Instalar em `/usr/local/bin`

```bash
# Exemplo para x86_64 (amd64):
sudo curl -L -o /usr/local/bin/bazelisk \
  https://github.com/bazelbuild/bazelisk/releases/latest/download/bazelisk-linux-amd64

sudo chmod +x /usr/local/bin/bazelisk
```

### 3. (Opcional) Criar o alias “bazel” apontando para o bazelisk

```bash
sudo ln -sf /usr/local/bin/bazelisk /usr/local/bin/bazel
```

### 4. Verificar a instalação

```bash
bazelisk --version
bazel --version   # se você criou o symlink
```

## Opção 2) Instalar no seu `$HOME` (sem sudo)

### 1. Baixar para `~/.local/bin`

```bash
mkdir -p ~/.local/bin

curl -L -o ~/.local/bin/bazelisk \
  https://github.com/bazelbuild/bazelisk/releases/latest/download/bazelisk-linux-amd64

chmod +x ~/.local/bin/bazelisk
ln -sf ~/.local/bin/bazelisk ~/.local/bin/bazel
```

### 2. Garantir que `~/.local/bin` está no `PATH`
Adicione ao seu `~/.bashrc` ou `~/.zshrc`:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

Depois, recarregue o shell:

```bash
source ~/.bashrc  # ou source ~/.zshrc
```

### 3. Verificar

```bash
bazelisk --version
bazel --version
```

## Como o Bazelisk escolhe a versão do Bazel
No repositório do seu projeto, o Bazelisk normalmente procura por:

- um arquivo **`.bazelversion`** (ex.: `7.3.1`)
- ou configurações equivalentes do Bazel

Se não encontrar, ele usa uma versão padrão.

## Dica: descobrir sua arquitetura
Se você não tem certeza se sua máquina é `amd64` ou `aarch64`, rode:

```bash
uname -m
```

- Se aparecer algo como `x86_64`, use **amd64**.
- Se aparecer `aarch64` ou `arm64`, use **arm64**.