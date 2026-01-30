> As descrições seguem um padrão técnico adequado para documentação de projetos AOSP, focando em dependências, ferramentas de build e integração de baixo nível.

# Guia (genérico) — Build do LineageOS 21 (Android 14) para o **Moto G100** (codename: **nio**)

> Nota importante: eu **não tenho acesso ao seu histórico completo de conversas anteriores** nesta janela. Então este arquivo é um **roteiro genérico e completo** para compilar o LineageOS 21 para o Moto G100 a partir dos repositórios do Lineage. Se você colar aqui os **nomes exatos dos seus repositórios** (device/vendor/kernel), **branchs** e **erros de build**, eu adapto o passo a passo ao seu caso.

## 0) Premissas / antes de começar

- O LineageOS 21 corresponde ao **Android 14**.
- O Moto G100 normalmente usa codename **`nio`**.
- O aparelho é **A/B** (slots), com partições dinâmicas e normalmente exige uso de **fastbootd** para flash de partições “dinâmicas”.
- Você vai precisar (1) do **código-fonte** (LineageOS 21), (2) **device tree**, (3) **kernel tree**, (4) **vendor/proprietary blobs** compatíveis.

## 1) Preparar o ambiente de build (Linux)

Recomendação prática: **Ubuntu 20.04/22.04 x86_64** com bastante espaço.

- CPU: 8+ cores recomendado
- RAM: 16–32 GB (mais é melhor)
- Disco: **250 GB+** livres (repo + out + caches)

### 1.1 Dependências (pacotes)

Instale as dependências comuns de builds AOSP/Lineage (os nomes variam por distro). Em Ubuntu costuma envolver:

- toolchain e build essentials: `gcc`, `g++`, `make`, `ninja-build`
- libs: `libssl-dev`, `zlib1g-dev`, `libncurses5`/`libncurses5-dev`, `libncurses-dev`
- utilitários: `git`, `curl`, `wget`, `zip`, `unzip`, `bc`, `bison`, `flex`, `gperf`, `python3`, `python3-pip`, `rsync`, `cmake`, `ccache`, `openjdk-17-jdk`

**Java:** para Android 14/Lineage 21, normalmente **JDK 17** é o padrão.

### 1.2 Configurar `ccache`

`ccache` acelera builds repetidos.

```bash
export USE_CCACHE=1
export CCACHE_EXEC=$(command -v ccache)
ccache -M 50G
```

Sugestão: coloque exports em `~/.bashrc`.

## 2) Baixar as fontes do LineageOS 21

### 2.1 Instalar `repo`

Se você já usa AOSP/Lineage, provavelmente já tem `repo`. Caso contrário, instale conforme sua prática (binário `repo` no PATH).

### 2.2 Inicializar e sincronizar

```bash
mkdir -p ~/android/lineage21
cd ~/android/lineage21

repo init -u https://github.com/LineageOS/android.git -b lineage-21.0
repo sync -c -j$(nproc --all) --force-sync --no-clone-bundle --no-tags
```

Observações:
- `-c` sincroniza só a branch atual (reduz volume)
- `--force-sync` ajuda quando há divergências locais

## 3) Adicionar as árvores do Moto G100 (device/kernel/vendor)

Você tem dois cenários:

### Cenário A — as árvores oficiais já existem no Lineage

Em alguns aparelhos, o device tree/kernel/vendor já estão no GitHub do Lineage.

Você pode localizar e fazer sync via `local_manifests`.

### Cenário B — você usa árvores de um maintainer/fork

Se o G100 não estiver “pronto” no Lineage oficial para o 21, você precisa usar repositórios de terceiros (maintainer) **na branch correta**.

### 3.1 Criar `local_manifest`

Crie:

- `.repo/local_manifests/nio.xml`

Exemplo (VOCÊ deve ajustar `remote`, `name` e `revision`):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<manifest>
  <project path="device/motorola/nio" name="SEU_ORG/device_motorola_nio" revision="lineage-21.0" />
  <project path="kernel/motorola/sm8250" name="SEU_ORG/kernel_motorola_sm8250" revision="lineage-21.0" />
  <project path="vendor/motorola/nio" name="SEU_ORG/vendor_motorola_nio" revision="lineage-21.0" />
</manifest>
```

Depois:

```bash
repo sync -c -j$(nproc --all)
```

## 4) Proprietary blobs (vendor) e extração

O Lineage precisa de blobs proprietários (câmera, rádio, DSP, etc.). Há duas abordagens:

### 4.1 Usar vendor já pronto

Se seu repositório `vendor/motorola/nio` já inclui blobs (ou scripts para baixar), ótimo.

### 4.2 Extrair do aparelho (recomendado quando você mantém a árvore)

Pré-requisitos:
- aparelho com bootloader desbloqueado
- ROM/firmware base **compatível** (muitas árvores assumem uma versão mínima)
- `adb` funcionando

Passo típico:

```bash
cd device/motorola/nio

# opcional: limpar extrações antigas
rm -rf ../../../vendor/motorola/nio

# com o aparelho ligado e autorizado no adb
adb devices

./extract-files.sh
```

Notas:
- o script e a lista de arquivos vêm do seu `device tree` (ex.: `proprietary-files.txt`).
- alguns dispositivos extraem via `adb root` (em builds userdebug/eng) ou via métodos alternativos.

## 5) Configurar o ambiente de build

No diretório raiz das fontes:

```bash
cd ~/android/lineage21
source build/envsetup.sh
```

### 5.1 Selecionar o alvo (lunch)

```bash
lunch lineage_nio-userdebug
```

Se o alvo não aparecer:
- confirme se `device/motorola/nio/AndroidProducts.mk` existe
- verifique se o produto se chama mesmo `lineage_nio`

## 6) Compilar (build)

Build “padrão LOS”:

```bash
mka bacon
```

O zip final geralmente aparece em algo como:

- `out/target/product/nio/lineage-21.0-*.zip`

Dicas:
- primeira build pode levar 1–3 horas (dependendo da máquina)
- se falhar, guarde o erro completo e rode com menos paralelismo (`-j`) se faltar RAM

## 7) Flash / instalação no Moto G100

> Atenção: flashing incorreto pode brickar. Tenha certeza do procedimento do seu device tree.

Em geral, o fluxo em aparelhos A/B e com partições dinâmicas envolve:

1. Desbloquear bootloader
2. Estar em firmware/baseband compatível
3. Usar recovery (Lineage Recovery / custom recovery) **ou** `fastbootd`

### 7.1 Entrar em fastboot / fastbootd

- `fastboot` é o modo bootloader.
- `fastbootd` é o modo userspace fastboot (frequentemente necessário para partições dinâmicas).

Normalmente:

```bash
adb reboot bootloader
fastboot devices

# para ir ao fastbootd (se suportado):
fastboot reboot fastboot
```

### 7.2 Instalar via recovery / sideload

Se você tiver Lineage Recovery:

- “Apply update” → “Apply from ADB”

No PC:

```bash
adb sideload out/target/product/nio/lineage-21.0-*.zip
```

Pode ser necessário flashar também:
- `boot.img` / `vendor_boot.img` (dependendo da árvore)
- `dtbo.img`

Esses detalhes variam por implementação.

## 8) Pontos comuns de troubleshooting

### 8.1 Erros de Java / versão do JDK

- Confirme que você está usando **JDK 17**.

### 8.2 “No rule to make target …” / faltando device tree

- `repo sync` não trouxe `device/motorola/nio`
- `lunch` não encontra produto
- `AndroidProducts.mk` e `lineage_nio.mk` ausentes/incorretos

### 8.3 Falhas em SEPolicy

No Android 14, SELinux tende a ser mais estrito.
- Ajuste regras no device tree e/ou vendor sepolicy
- Verifique logs do build para tipos/atributos ausentes

### 8.4 Problemas com blobs incompatíveis

Sintomas:
- build completa, mas bootloop
- Wi‑Fi/Bluetooth/câmera não funciona

Ações:
- extraia blobs do firmware correto
- valide correspondência de branch (Android 14) com blobs

### 8.5 AVB / verificação e vbmeta

Alguns fluxos exigem desativar verificação ou usar `vbmeta` apropriado.
Isso é altamente específico do aparelho/árvore — siga as instruções do maintainer.

## 9) Checklist rápido (resumo)

- [ ] Ubuntu ok, **JDK 17**, deps instaladas
- [ ] `repo init -b lineage-21.0` + `repo sync`
- [ ] `device/motorola/nio`, `kernel/...`, `vendor/motorola/nio` presentes e na branch certa
- [ ] blobs extraídos/baixados com sucesso
- [ ] `source build/envsetup.sh`
- [ ] `lunch lineage_nio-userdebug`
- [ ] `mka bacon`
- [ ] zip gerado em `out/target/product/nio/`
- [ ] método de instalação validado (recovery/fastbootd)

## 10) O que eu preciso de você para deixar este guia “exatamente igual ao seu histórico”

Cole aqui (pode ser em partes):

1. O nome/URL dos seus repos `device`, `kernel` e `vendor` (ou o conteúdo do seu `local_manifest`).
2. O resultado de `lunch` (lista ou o produto que você usa).
3. Qual ROM/firmware base você está usando no aparelho (Android 12/13/14, build da Motorola etc.).
4. Se você pretende instalar via **Lineage Recovery**, **TWRP**, ou **fastboot**.

Com isso eu ajusto o markdown para ficar 100% alinhado ao seu setup.