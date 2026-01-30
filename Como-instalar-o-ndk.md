# Tutorial: Instalando o Android NDK no Linux com sdkmanager

> Author: @Dayvson Silva
>
> Date: 29/01/2026

Este tutorial mostra passo a passo como:

- Configurar as **Command Line Tools** do Android no Linux.
- Instalar uma versão específica do **Android NDK** via `sdkmanager` (ex.: NDK 20.x para API 29).
- Resolver erros comuns, como:
  - `Warning: Failed to read or create install properties file`
  - Travar em `10% Installing NDK (Side by side)`

---

## 1. Pré-requisitos

Antes de tudo, verifique se você tem:

- **Java (JDK)** instalado.
- **unzip** para descompactar o arquivo das Command Line Tools.

No terminal:

```bash
unzip -v 2>/dev/null || echo "unzip não instalado"
java -version || echo "java não instalado"
```

Em distribuições baseadas em Debian/Ubuntu, se faltar algo:

```bash
sudo apt update
sudo apt install unzip default-jdk -y
```

---

## 2. Configurar as Android Command Line Tools

Suponha que você baixou o arquivo:

`commandlinetools-linux-13114758_latest.zip`

1. Crie a pasta para o SDK:

```bash
mkdir -p ~/Android
```

2. Mova o arquivo para lá (ajuste o caminho se necessário):

```bash
mv ~/Downloads/commandlinetools-linux-13114758_latest.zip ~/Android/
cd ~/Android
```

3. Descompacte o arquivo:

```bash
unzip commandlinetools-linux-13114758_latest.zip
```

Normalmente ele cria uma pasta `cmdline-tools/`. A organização recomendada é:

```bash
mkdir -p cmdline-tools/latest
mv cmdline-tools/* cmdline-tools/latest/ 2>/dev/null || true
```

Você deve acabar com algo como:

- `~/Android/cmdline-tools/latest/bin/sdkmanager`
- `~/Android/cmdline-tools/latest/bin/avdmanager`

---

## 3. Configurar variáveis de ambiente

Edite o arquivo de configuração do seu shell (`~/.bashrc` se usa bash, `~/.zshrc` se usa zsh). Exemplo com bash:

```bash
nano ~/.bashrc
```

Adicione ao final:

```bash
# Android SDK
export ANDROID_SDK_ROOT="$HOME/Android"
export ANDROID_HOME="$HOME/Android"
export PATH="$ANDROID_SDK_ROOT/cmdline-tools/latest/bin:$ANDROID_SDK_ROOT/platform-tools:$PATH"
```

Salve, feche e recarregue:

```bash
source ~/.bashrc
```

Teste o `sdkmanager`:

```bash
sdkmanager --version
```

Se mostrar um número de versão (por exemplo, `12.x`), está funcionando.

---

## 4. Aceitar licenças do SDK

Alguns comandos vão pedir aceitação de licença. Para antecipar isso, execute:

```bash
yes | sdkmanager --licenses
```

Você verá algo assim:

```text
January 16, 2019
---------------------------------------
Accept? (y/N): y
```

Digite `y` quando pedir confirmação (ou deixe o `yes |` cuidar disso automaticamente).

---

## 5. Listar versões de NDK disponíveis

Para ver quais versões do NDK existem no seu SDK atual:

```bash
sdkmanager --list | grep ndk
```

Saída típica (exemplo):

```text
ndk;20.0.5594570
ndk;20.1.5948944
ndk;23.1.7779620
...
```

Se você quer algo compatível com **API 29 / Android 10**, uma escolha comum é a **NDK 20.1.5948944**.

Para filtrar apenas NDK 20.x:

```bash
sdkmanager --list | grep "ndk;20"
```

---

## 6. Instalar uma versão específica do NDK

Exemplo: instalar **NDK 20.1.5948944**.

```bash
sdkmanager "ndk;20.1.5948944"
```

Se aparecer a tela de licença:

```text
January 16, 2019
---------------------------------------
Accept? (y/N): y
```

Digite `y` para continuar.

Após concluir, o NDK deve ser instalado em:

```bash
$ANDROID_SDK_ROOT/ndk/20.1.5948944
```

Verifique:

```bash
ls "$ANDROID_SDK_ROOT/ndk"
ls "$ANDROID_SDK_ROOT/ndk/20.1.5948944"
```

Você deve ver subpastas como `build`, `toolchains`, etc.

---

## 7. Configurar ANDROID_NDK_HOME (opcional, mas recomendado)

Para alguns projetos e ferramentas, é útil definir `ANDROID_NDK_HOME`.

Edite novamente seu `~/.bashrc`:

```bash
nano ~/.bashrc
```

E adicione (ajustando a versão se necessário):

```bash
export ANDROID_NDK_HOME="$ANDROID_SDK_ROOT/ndk/20.1.5948944"
export PATH="$ANDROID_NDK_HOME:$PATH"
```

Recarregue:

```bash
source ~/.bashrc
```

Teste:

```bash
ls "$ANDROID_NDK_HOME"
```

Se listar as pastas do NDK, está tudo certo.

---

## 8. Erros comuns e como resolver

### 8.1. `Warning: Failed to read or create install properties file`

Exemplo de saída:

```text
January 16, 2019
---------------------------------------
Accept? (y/N): y
Warning: Failed to read or create install properties file.
[===                                    ] 10% Installing NDK (Side by side) 29.0
```

Este erro geralmente significa que o `sdkmanager` **não conseguiu criar ou escrever** um arquivo de controle (de instalação) na pasta do SDK.

#### Causas mais comuns

1. **Permissões insuficientes na pasta do SDK** (`~/Android`).
2. **Restos de instalação anterior corrompida** em pastas temporárias.
3. **Variáveis de ambiente confusas** (mais de um SDK ou root incorreto).

#### Passo a passo para corrigir

1. **Garantir que a pasta é sua e gravável**:

```bash
sudo chown -R $USER:$USER ~/Android
chmod -R u+rwx ~/Android
```

2. **Apagar temporários do SDK** (caso alguma instalação anterior tenha falhado):

```bash
rm -rf ~/Android/temp/
rm -rf ~/Android/.temp/
```

3. **Rodar o sdkmanager apontando explicitamente o diretório do SDK**:

```bash
cd ~/Android/cmdline-tools/latest/bin
./sdkmanager --sdk_root=$HOME/Android "ndk;20.1.5948944"
```

4. **Adicionar o modo verboso para depuração (opcional)**:

```bash
./sdkmanager --sdk_root=$HOME/Android "ndk;20.1.5948944" --verbose
```

Isso mostrará exatamente em qual caminho ele está tentando criar o tal arquivo de propriedades.

### 8.2. Instalação trava em 10% (`10% Installing NDK (Side by side)`)

Se a barra de progresso fica parada em algo como:

```text
[===                                    ] 10% Installing NDK (Side by side) 29.0
```

Verifique:

1. **Espaço em disco**:

```bash
df -h .
```

O NDK pode exigir alguns GB livres para baixar e descompactar.

2. **Versão do Java**:

Use Java 11 ou 17, que costumam ser mais compatíveis com as ferramentas do Android.

```bash
java -version
```

Se estiver usando algo muito novo (ex.: Java 21) e sua versão das Command Line Tools for antiga, isso pode causar problemas.

3. **Permissões (mesmo passo da seção anterior)**:

```bash
sudo chown -R $USER:$USER ~/Android
chmod -R u+rwx ~/Android
```

Depois, tente de novo:

```bash
cd ~/Android/cmdline-tools/latest/bin
./sdkmanager --sdk_root=$HOME/Android "ndk;20.1.5948944"
```

---

## 9. Resumo rápido dos comandos principais

```bash
# Criar pasta e mover as Command Line Tools
mkdir -p ~/Android
mv ~/Downloads/commandlinetools-linux-13114758_latest.zip ~/Android/
cd ~/Android
unzip commandlinetools-linux-13114758_latest.zip
mkdir -p cmdline-tools/latest
mv cmdline-tools/* cmdline-tools/latest/ 2>/dev/null || true

# Variáveis de ambiente (em ~/.bashrc)
export ANDROID_SDK_ROOT="$HOME/Android"
export ANDROID_HOME="$HOME/Android"
export PATH="$ANDROID_SDK_ROOT/cmdline-tools/latest/bin:$ANDROID_SDK_ROOT/platform-tools:$PATH"

# Recarregar shell
aource ~/.bashrc

# Aceitar licenças
yes | sdkmanager --licenses

# Listar NDKs disponíveis
sdkmanager --list | grep ndk

# Instalar NDK 20.1.5948944
sdkmanager "ndk;20.1.5948944"

# (Se der erro de propriedades / travar em 10%)
sudo chown -R $USER:$USER ~/Android
chmod -R u+rwx ~/Android
rm -rf ~/Android/temp/ ~/Android/.temp/
cd ~/Android/cmdline-tools/latest/bin
./sdkmanager --sdk_root=$HOME/Android "ndk;20.1.5948944" --verbose

# Configurar ANDROID_NDK_HOME
export ANDROID_NDK_HOME="$ANDROID_SDK_ROOT/ndk/20.1.5948944"
export PATH="$ANDROID_NDK_HOME:$PATH"
```

---

Com esses passos, você consegue:

- Deixar as Command Line Tools configuradas no Linux.
- Instalar uma versão específica do NDK.
- Diagnosticar e corrigir erros de permissão e travamentos comuns durante a instalação.

Se tiver alguma mensagem de erro diferente da mostrada aqui, copie e cole o texto completo no terminal e use neste formato de tutorial, ou compartilhe para investigar o problema passo a passo.