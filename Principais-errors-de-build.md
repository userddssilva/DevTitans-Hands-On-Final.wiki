> Author: @Dayvson Silva
>
> Date: 29/01/2026

Este documento resume, em formato de explicação e com foco nos **principais erros**, a experiência de compilar e instalar uma build **LineageOS 21 (Android 14)** feita pelo próprio usuário no **Motorola Moto G100 (codename: `nio`)**.

> Os errors ocorreram principalmente por flash primeiro o device com versão 16 do Android e depois executar o comando de extract para o Android 14.

## Contexto
O objetivo era:

- Compilar uma ROM LineageOS 21 para o `nio`.
- Flashar a ROM no aparelho.
- Validar boot e funcionamento de hardware (principalmente **touchscreen**).

Durante o processo, surgiram dois problemas principais:

1. **AVB / Anti-rollback (vbmeta)** durante o flash.
2. **Touchscreen sem funcionar** após o boot, causado por **firmware ausente no filesystem do device**.

---

## 1) Erro de flash: AVB Anti-Rollback no `vbmeta`

### Sintoma
Durante o flash apareceu o aviso/erro:

- `vbmeta_a anti rollback downgrade, 0 vs 13`

### O que isso significa
O Android Verified Boot (AVB) mantém um **índice de rollback** (“rollback index”) para impedir que imagens mais antigas (potencialmente vulneráveis) sejam instaladas.

- O dispositivo esperava **13** (estado do bootloader/slot já “queimado” por updates oficiais)
- A imagem `vbmeta.img` da build estava com índice **0**

Isso dispara a proteção de downgrade (anti-rollback).

### O que foi feito
Apesar do aviso, o processo de flash terminou com `OKAY`, e o device conseguiu **dar boot** — então o problema não bloqueou o boot naquele cenário.

### Como corrigir “do jeito certo”
Em builds que você quer tornar repetíveis/robustas, as opções típicas são:

- Ajustar o rollback index do `vbmeta` via `avbtool` (solução correta)
- Usar `vbmeta` vazio / desabilitar verificação (solução mais simples, mas menos ideal)

---

## 2) Erro pós-boot: Touchscreen não funciona

### Sintoma
O sistema iniciava, mas **não havia resposta ao toque**.

### Diagnóstico: o driver existe, mas não gera eventos
Foram verificadas evidências de que o kernel estava expondo o dispositivo de input:

- `/dev/input/event3` aparecia com nome **`NVTCapacitiveTouchScreen`**
- `getevent` listava o device
- Porém `getevent /dev/input/event3` **não mostrava eventos** ao tocar

Isso indicava que o driver carregou, mas não inicializou o hardware.

---

## 3) Causa raiz: falha ao carregar firmware do touch (`novatek_ts_fw.bin`)

### Evidência no `dmesg`
Os logs mostravam explicitamente que o driver do touch (Novatek) tentou carregar firmware e falhou:

- `filename is novatek_ts_fw.bin`
- `Falling back to sysfs fallback for: novatek_ts_fw.bin`
- `firmware load failed, ret=-11`

### Interpretação
O driver estava correto e inicializando, mas faltava o **blob proprietário** necessário para o touchscreen funcionar:

- `novatek_ts_fw.bin`

Esse arquivo não é open-source e normalmente precisa ser extraído do stock ROM e **empacotado corretamente** na ROM custom.

---

## 4) “O arquivo existe no source, mas não existe no device” (erro de empacotamento)

### Descoberta importante
No ambiente de build, o arquivo foi encontrado em caminhos como:

- `vendor/motorola/nio/proprietary/vendor/firmware/novatek_ts_fw.bin`

Ou seja:

- ✅ O blob existia no repositório/árvore de vendor
- ❌ Mas **não aparecia no device** em runtime

### Verificação no device
Foi verificado que:

- `/vendor` montava
- `/vendor/firmware_mnt` montava
- Porém o arquivo **não existia** em nenhum local esperado

No `nio`, o firmware efetivamente usado ficava no mount:

- `/vendor/firmware_mnt/image/`  

E lá não havia `novatek_ts_fw.bin`.

### Principal erro na build
O problema não era “driver”, nem “SELinux”, nem “input framework”. Era:

> O sistema de build estava **extraindo** o blob, mas não estava **instalando/empacotando** o arquivo na partição/mountpoint que o driver realmente usa.

---

## 5) Workaround (prova de que era só o firmware no lugar certo)

Para confirmar, foi feito um teste manual com root + remount:

```bash
adb root
adb remount
adb push vendor/motorola/nio/proprietary/vendor/firmware/novatek_ts_fw.bin /vendor/firmware_mnt/image/novatek_ts_fw.bin
adb shell chmod 644 /vendor/firmware_mnt/image/novatek_ts_fw.bin
adb reboot
```

### Resultado
- ✅ Após reboot, **touch voltou a funcionar**.

Isso provou que:

- O driver estava OK
- O firmware era o correto
- O único erro era **o blob não estar incluído na imagem/partição certa**

---

## 6) Problema remanescente: Touch não funciona no Lineage Recovery

### Sintoma
Mesmo com touch funcionando no Android iniciado normalmente, o **touch não funciona no Lineage Recovery**.

### Causa provável
Recovery normalmente roda em um ambiente diferente (ramdisk/partições diferentes do sistema completo). É comum que:

- Partições como `firmware`/`firmware_mnt` não sejam montadas no recovery
- O firmware do touch não esteja disponível no ambiente do recovery

Então o mesmo driver, no recovery, volta a ficar “sem firmware”.

### Direção de correção
Para ter touch no recovery, costuma ser necessário:

- Garantir que o recovery monte a partição de firmware, **ou**
- Embutir o firmware no ambiente do recovery (ramdisk/estrutura suportada), conforme o device tree suportar.

---

## Lições aprendidas (o que mais “pegou” na build do `nio`)

1. **Anti-rollback do AVB** pode aparecer mesmo em builds que bootam; é um alerta de integridade/segurança que deve ser tratado para builds reprodutíveis.
2. Quando um device de input aparece em `/dev/input`, mas não gera eventos, o problema pode ser **firmware do driver**, não framework.
3. Para Motorola (e especialmente `nio`), **o caminho real do firmware importa**: neste caso, o driver dependia de `/vendor/firmware_mnt/image/`.
4. Ter o arquivo em `vendor/.../proprietary/` **não garante** que ele está no aparelho: o erro mais comum é **empacotamento para a partição errada**.

---

## Checklist de validação rápida (para futuras builds)

- Verificar firmware no local correto:

```bash
adb shell ls -la /vendor/firmware_mnt/image | grep -i novatek
```

- Verificar logs do driver:

```bash
adb shell dmesg | grep -i -E "nvt|novatek|firmware" | tail -200
```

- Confirmar eventos do touch:

```bash
adb shell getevent -l /dev/input/event3
```