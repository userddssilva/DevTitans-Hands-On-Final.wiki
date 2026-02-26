# Tutorial: Implementação do LiteRt (Gemma) no SystemUI (Android 14)

> Author: @Dayvson Silva
>
> Date: 29/01/2026

Este guia detalha a criação do pacote `com.android.systemui.litert` para integrar resumos de notificações em tempo real utilizando o modelo Gemma via LiteRt (TensorFlow Lite) rodando localmente no dispositivo.

---

## 1. Estrutura do Pacote
O pacote é composto por três componentes principais:
1. **`LiteRtSummarizer`**: Gerencia a execução do binário nativo e o streaming de saída.
2. **`LiteRtNotificationManager`**: Controla a interface de usuário (notificações) e o canal de comunicação.
3. **`NotificationSummaryHook`**: Intercepta as notificações do sistema e dispara o processo de resumo.

---

## 2. Passo a Passo do Desenvolvimento

### Passo 1: Preparação do Ambiente e Binários
Certifique-se de que o binário `litert_lm_main` e o modelo `.litertlm` estão nos locais corretos com as permissões adequadas:
- **Binário**: `/system/bin/litert_lm_main` (Permissão: `755`)
- **Modelo**: `/data/litert/gemma-3n-E2B-it-int4.litertlm` (Permissão: `644`)
- **SELinux**: O domínio `platform_app` deve ter permissão de execução para `litert_lm_exec`.

### Passo 2: Implementação do `LiteRtSummarizer`
Este componente utiliza `ProcessBuilder` para executar o binário. A chave para o "efeito streaming" é ler o `InputStream` linha a linha enquanto o processo está ativo.

```java
// Exemplo de lógica de leitura
while ((line = reader.readLine()) != null) {
    if (line.startsWith("input_prompt:")) { capturando = true; continue; }
    if (isLogLine(line)) continue;
    if (capturando) callback.onToken(line);
}
```

### Passo 3: Gerenciamento de Notificações
Crie um canal de notificação dedicado com `IMPORTANCE_LOW` para evitar alertas sonoros repetitivos durante as atualizações de texto.
- Use `setOnlyAlertOnce(true)` para que a notificação não "vibre" a cada novo token.
- Use `setOngoing(true)` enquanto o processamento estiver ativo.

### Passo 4: Interceptação (Hook)
No seu `NotificationListenerService` ou Hook de sistema:
1. Extraia o texto usando `Notification.EXTRA_BIG_TEXT`.
2. **Importante**: Filtre notificações de grupo usando `(notification.flags & Notification.FLAG_GROUP_SUMMARY) != 0`. Isso evita que a IA tente resumir frases como "2 novas mensagens".

---

## 3. Sessão de Erros e Soluções (Troubleshooting)

### Erro: `CANNOT LINK EXECUTABLE: library "libandroid.so" not found`
- **Causa**: O binário está na partição `/vendor` tentando acessar bibliotecas da `/system`.
- **Solução**: Mova o binário para `/system/bin` e remova `vendor: true` do `Android.bp`.

### Erro: `PERMISSION_DENIED: open() failed` no arquivo do modelo
- **Causa**: O SELinux ou permissões Linux impedem o `platform_app` de ler o arquivo em `/data/vendor/litert`.
- **Solução**: Mova o modelo para `/data/litert/`, altere o dono para `shell:shell` e aplique o label `u:object_r:litert_data_file:s0`.

### Erro: `INVALID_ARGUMENT: Failed to save serialized data` (Crash em GPU)
- **Causa**: O backend GPU tenta salvar um cache de compilação em um diretório onde o SystemUI não tem permissão de escrita.
- **Solução**: 
    1. Use `--backend=cpu` para estabilidade imediata.
    2. Ou dê permissão `rw_dir_perms` para `platform_app` no diretório de dados no arquivo `.te`.

### Erro: IA responde "Qual é a sua pergunta?" em vez de resumir
- **Causa**: O prompt enviado foi algo como "2 notificações".
- **Solução**: Verifique a lógica de extração de texto. Certifique-se de que o `FLAG_GROUP_SUMMARY` está sendo ignorado e que o `EXTRA_TEXT` não está vazio.

### Erro: `neverallow` check failed durante o build da Policy
- **Causa**: Violação das regras de isolamento entre System e Vendor no Android 14.
- **Solução**: Defina o domínio como `coredomain` e certifique-se de que os tipos de arquivo são `system_file_type`.

---

## 4. Comandos Úteis para Debug
- **Ver logs em tempo real**: `adb logcat | grep -E "LiteRt|NotificationSummary"`
- **Verificar permissões SELinux**: `adb shell ls -lZ /data/litert`
- **Testar binário manualmente**: `adb shell /system/bin/litert_lm_main --backend=cpu --model_path=... --input_prompt="Teste"`

## 5. Diagrama
<img width="1928" height="1200" alt="litert-package" src="https://github.com/user-attachments/assets/fc5b3de4-b9be-4308-8cd6-d8574bb1ec3c" />