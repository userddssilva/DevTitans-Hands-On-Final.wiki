

Este documento descreve a implementação da estrutura base do system service, incluindo a definição da interface AIDL, implementação do serviço e registro no SystemServer.

---

## Visão Geral

O desenvolvimento do `NotificationSummarizerService` foi dividido em cinco etapas:

1. Criação da interface AIDL (`INotificationSummarizer.aidl`)
2. Implementação do serviço (`NotificationSummarizerService.java`)
3. Registro do serviço no `SystemServer.java`
4. Adição da constante de serviço em `Context.java`
5. Compilação e validação

---

## Passo 1: Criação da Interface AIDL

### Objetivo

Definir a interface de comunicação entre o `NotificationManagerService` e o `NotificationSummarizerService` utilizando AIDL (Android Interface Definition Language).

### Localização do Arquivo

```
frameworks/base/core/java/android/app/INotificationSummarizer.aidl
```

### Implementação

Navegue até o diretório:

```bash
cd aosp
cd frameworks/base/core/java/android/app/
```

Crie o arquivo `INotificationSummarizer.aidl`:

```bash
code INotificationSummarizer.aidl
```

**Conteúdo do arquivo:**

```aidl
package android.app;

/**
 * Interface for notification summarization service.
 * @hide
 */
interface INotificationSummarizer {
    /**
     * Summarizes the given notification text.
     * @param text The original notification text
     * @return The summarized text
     */
    String summarize(String text);
}
```

### Detalhes Técnicos

**Package:** `android.app` - Package padrão para interfaces de sistema relacionadas a aplicações.

**@hide:** Anotação Javadoc que indica que esta API não deve ser exposta no SDK público. System services internos frequentemente usam esta anotação.

**Método `summarize`:**
- **Parâmetro:** `String text` - Texto completo da notificação (título + corpo)
- **Retorno:** `String` - Texto resumido
- **Comportamento esperado:** Processamento síncrono. Para MVP, retorna texto truncado. Posteriormente, invocará inferência do modelo TFLite.

**Nota sobre compilação:** O arquivo AIDL será automaticamente detectado e compilado pelo build system devido ao padrão `**/*.aidl` definido em `frameworks/base/core/java/Android.bp`. Não é necessário modificar arquivos de build nesta etapa.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/374c3afd-1707-4c1e-a09b-c7c83e4ab3b3" />


---

## Passo 2: Implementação do NotificationSummarizerService

### Objetivo

Implementar o system service que estenderá a interface AIDL definida anteriormente e fornecerá a lógica de resumo.

### Localização do Arquivo

```
frameworks/base/services/core/java/com/android/server/NotificationSummarizerService.java
```

### Implementação

Navegue até o diretório:

```bash
cd frameworks/base/services/core/java/com/android/server/
```

Crie o arquivo `NotificationSummarizerService.java`:

```bash
code NotificationSummarizerService.java
```

**Conteúdo do arquivo:**

```java
package com.android.server;

import android.app.INotificationSummarizer;
import android.content.Context;
import android.os.RemoteException;
import android.util.Slog;

/**
 * System service for summarizing notification content.
 * 
 * This service provides an interface for other system components to request
 * summarization of notification text. In the MVP phase, it implements a simple
 * truncation algorithm. Future versions will integrate TensorFlow Lite with
 * the Gemma 2B model for intelligent summarization.
 */
public class NotificationSummarizerService extends INotificationSummarizer.Stub {
    private static final String TAG = "NotificationSummarizer";
    
    // Maximum length for summarized text in MVP (mock implementation)
    private static final int MAX_SUMMARY_LENGTH = 50;
    
    private final Context mContext;
    
    /**
     * Constructs a new NotificationSummarizerService.
     * 
     * @param context System context
     */
    public NotificationSummarizerService(Context context) {
        mContext = context;
        Slog.i(TAG, "NotificationSummarizerService created");
    }
    
    /**
     * Summarizes the given notification text.
     * 
     * MVP Implementation: Simple truncation with prefix.
     * Future Implementation: TFLite inference with Gemma 2B model.
     * 
     * @param text The original notification text
     * @return The summarized text
     * @throws RemoteException if the remote operation fails
     */
    @Override
    public String summarize(String text) throws RemoteException {
        // Validate input
        if (text == null || text.isEmpty()) {
            return text;
        }
        
        // Log summarization request (useful for debugging)
        Slog.d(TAG, "Summarizing text: " + text);
        
        // MVP: Mock implementation using simple truncation
        // TODO: Replace with TFLite inference after integration
        if (text.length() <= MAX_SUMMARY_LENGTH) {
            return text;
        }
        
        return "[RESUMO] " + text.substring(0, MAX_SUMMARY_LENGTH) + "...";
    }
    
    /**
     * Lifecycle callback called when service starts.
     * Used for initialization tasks such as loading ML models (future).
     */
    public void onStart() {
        Slog.i(TAG, "NotificationSummarizerService started");
        // Future: Initialize TFLite interpreter and load Gemma model here
    }
}
```

### Detalhes Técnicos

**Herança:** A classe estende `INotificationSummarizer.Stub`, que é a classe base gerada automaticamente pelo compilador AIDL. Esta classe implementa a interface Binder necessária para IPC.

**Context:** O serviço recebe e armazena uma referência ao contexto do sistema, que será necessário futuramente para acessar recursos e outras APIs do sistema.

**RemoteException:** Declarada no método `summarize()` conforme exigido pela interface AIDL. Permite que erros de IPC sejam propagados ao caller.

**Mock Implementation:** A lógica atual trunca o texto em 50 caracteres e adiciona prefixo `[RESUMO]`. Este comportamento será substituído por inferência TFLite mantendo a mesma assinatura do método.

**Thread Safety:** Não implementada no MVP pois o mock é stateless. Quando integrar TFLite, será necessário considerar sincronização se o modelo não for thread-safe.

<img width="1018" height="904" alt="image" src="https://github.com/user-attachments/assets/637106d1-288a-4c7e-a5fe-87d785952e85" />

---

## Passo 3: Registro no SystemServer

### Objetivo

Registrar o `NotificationSummarizerService` no `SystemServer` para que seja inicializado durante o boot do sistema e fique disponível via Binder.

### Localização do Arquivo

```
frameworks/base/services/java/com/android/server/SystemServer.java
```

### Implementação

Abra o arquivo:

```bash
code frameworks/base/services/java/com/android/server/SystemServer.java
```

#### 3.1 Adicionar Import

Localize a seção de imports no início do arquivo e adicione:

```java
import com.android.server.NotificationSummarizerService;
```

**Posicionamento:** Insira em ordem alfabética junto com outros imports de `com.android.server.*`.

#### 3.2 Registrar o Serviço

Localize o método `startOtherServices()` no arquivo. Este método é responsável por inicializar serviços não-críticos do sistema.

Procure por outros registros de serviços usando `ServiceManager.addService()` como referência de posicionamento.

Adicione o seguinte bloco de código:

```java
// Notification Summarizer Service
try {
    Slog.i(TAG, "Notification Summarizer Service");
    NotificationSummarizerService notificationSummarizer = 
        new NotificationSummarizerService(context);
    ServiceManager.addService("notification_summarizer", notificationSummarizer);
    notificationSummarizer.onStart();
} catch (Throwable e) {
    reportWtf("starting Notification Summarizer Service", e);
}
```

### Detalhes Técnicos

**ServiceManager.addService():** Registra o serviço no Service Manager do Android, tornando-o acessível via Binder. O primeiro parâmetro (`"notification_summarizer"`) é o nome do serviço usado para lookup.

**Context:** O objeto `context` disponível no método `startOtherServices()` é o contexto do sistema, passado ao construtor do serviço.


<img width="1063" height="709" alt="image" src="https://github.com/user-attachments/assets/ebaa4907-f14b-40f7-beaf-ab4882545485" />

---

## Passo 4: Adição de Constante no Context

### Objetivo

Definir uma constante pública para o nome do serviço, seguindo o padrão do AOSP para descoberta de system services.

### Localização do Arquivo

```
frameworks/base/core/java/android/content/Context.java
```

### Implementação

Abra o arquivo:

```bash
code frameworks/base/core/java/android/content/Context.java
```

Localize a seção onde outras constantes de serviço são definidas (procure por `NOTIFICATION_SERVICE`).

Adicione a seguinte constante logo após `NOTIFICATION_SERVICE`:

```java
/**
 * Use with {@link #getSystemService(String)} to retrieve a
 * {@link android.app.INotificationSummarizer} for summarizing notifications.
 *
 * @see #getSystemService(String)
 * @hide
 */
public static final String NOTIFICATION_SUMMARIZER_SERVICE = "notification_summarizer";
```

### Detalhes Técnicos

**Naming Convention:** O nome da constante segue o padrão `<SERVICE_NAME>_SERVICE` usado consistentemente no AOSP.

**Valor da String:** Deve corresponder exatamente ao nome usado em `ServiceManager.addService()` no `SystemServer`.

**@hide:** Similar ao AIDL, esta anotação indica que a constante não deve aparecer no SDK público.

**Uso futuro:** Embora não utilizado no MVP, permite que outros componentes do sistema obtenham referência ao serviço via:
```java
INotificationSummarizer summarizer = INotificationSummarizer.Stub.asInterface(
    ServiceManager.getService(Context.NOTIFICATION_SUMMARIZER_SERVICE)
);
```

**💡 Print sugerido:** Screenshot mostrando a constante adicionada no contexto de outras constantes de serviço (`NOTIFICATION_SERVICE`, etc).

---

## Passo 5: Compilação

### Objetivo

Compilar os módulos modificados (framework e services) para gerar os binários atualizados.

### Comandos

Navegue para a raiz do AOSP:

```bash
cd $ANDROID_BUILD_TOP
```

Configure o ambiente (se ainda não estiver configurado na sessão atual):

```bash
source build/envsetup.sh
lunch aosp_x86_64-eng  # Ou seu target customizado
```

Compile apenas os módulos necessários:

```bash
m framework services
```

**Tempo estimado:** 10-30 minutos dependendo do hardware e se é a primeira compilação ou incremental.

### Detalhes Técnicos

**Compilação incremental:** O comando `m` detecta automaticamente quais módulos foram modificados e recompila apenas o necessário, economizando tempo.

**Módulos compilados:**
- `framework`: Inclui o AIDL (`INotificationSummarizer.aidl`) e a constante em `Context.java`
- `services`: Inclui o `NotificationSummarizerService.java` e modificações no `SystemServer.java`

**Arquivos gerados:**
- `out/target/common/obj/JAVA_LIBRARIES/framework_intermediates/classes.jar` - Contém a interface AIDL compilada
- `out/target/product/<device>/system/framework/services.jar` - Contém o serviço compilado

**Verificação de erros:** O build system exibirá erros de compilação se houver problemas de sintaxe ou dependências faltantes. Erros comuns incluem imports ausentes ou tipos incompatíveis.

---

## Passo 6: Instalação e Validação

### 6.1 Instalação no Dispositivo/Emulador

#### Iniciar o emulador (se aplicável):

```bash
emulator
```

#### Instalar os binários compilados:

```bash
adb root
adb remount
adb sync
adb reboot
```

**Detalhes:**
- `adb root`: Reinicia o daemon ADB com privilégios root
- `adb remount`: Remonta as partições do sistema como leitura/escrita
- `adb sync`: Sincroniza todos os arquivos modificados em `out/` para o dispositivo
- `adb reboot`: Reinicia o dispositivo para carregar o novo código

**Tempo de reinicialização:** 1-3 minutos

**💡 Print sugerido:** Screenshot do terminal durante o processo de `adb sync` mostrando os arquivos sendo transferidos.

### 6.2 Verificação do Serviço

Após o dispositivo reiniciar, verifique se o serviço foi registrado corretamente:

```bash
adb shell service check notification_summarizer
```

**Output esperado:**
```
Service notification_summarizer: found
```

**Se retornar "not found":** O serviço não foi registrado. Possíveis causas:
- Código no `SystemServer.java` não foi adicionado corretamente
- Compilação falhou silenciosamente
- `adb sync` não transferiu os arquivos (verificar `adb remount`)

**💡 Print sugerido:** Screenshot do terminal mostrando o output `Service notification_summarizer: found`.

### 6.3 Verificação dos Logs

Verifique os logs do sistema para confirmar que o serviço foi inicializado:

```bash
adb logcat -d | grep NotificationSummarizer
```

**Output esperado:**
```
NotificationSummarizer: NotificationSummarizerService created
NotificationSummarizer: NotificationSummarizerService started
```

Se as mensagens aparecerem, o serviço foi inicializado com sucesso durante o boot.

**💡 Print sugerido:** Screenshot do logcat mostrando as mensagens de inicialização do serviço.

### 6.4 Verificação do SystemServer

Confirme que o `SystemServer` registrou o serviço sem erros:

```bash
adb logcat -d | grep "SystemServer.*Notification Summarizer"
```

**Output esperado:**
```
SystemServer: Notification Summarizer Service
```

Se houver erro, uma linha `reportWtf` aparecerá com o stacktrace.

---

## Resumo dos Arquivos Criados/Modificados

### Arquivos Criados

1. `frameworks/base/core/java/android/app/INotificationSummarizer.aidl`
   - Interface AIDL definindo o contrato do serviço

2. `frameworks/base/services/core/java/com/android/server/NotificationSummarizerService.java`
   - Implementação do system service

### Arquivos Modificados

3. `frameworks/base/services/java/com/android/server/SystemServer.java`
   - Adicionado import: `import com.android.server.NotificationSummarizerService;`
   - Adicionado registro do serviço no método `startOtherServices()`

4. `frameworks/base/core/java/android/content/Context.java`
   - Adicionada constante: `NOTIFICATION_SUMMARIZER_SERVICE`

---

## Checklist de Validação

Após concluir todos os passos, verifique:

- [ ] Arquivo `INotificationSummarizer.aidl` criado no caminho correto
- [ ] Arquivo `NotificationSummarizerService.java` criado no caminho correto
- [ ] Import adicionado em `SystemServer.java`
- [ ] Código de registro adicionado em `SystemServer.java`
- [ ] Constante adicionada em `Context.java`
- [ ] Compilação (`m framework services`) concluída sem erros
- [ ] `adb sync` executado com sucesso
- [ ] Dispositivo reiniciado
- [ ] Comando `service check notification_summarizer` retorna "found"
- [ ] Logs mostram mensagens de criação e início do serviço

---

## Troubleshooting

### Erro: "Package android.app does not exist"

**Causa:** O AIDL não foi compilado corretamente ou o framework não foi incluído no build.

**Solução:** Recompilar apenas o framework: `m framework`

### Erro: "Cannot find symbol: class NotificationSummarizerService"

**Causa:** O serviço não foi compilado no módulo services.

**Solução:** Verificar que o arquivo está no caminho correto e recompilar: `m services`

### Serviço retorna "not found"

**Causa:** Código de registro não foi executado ou `adb sync` não transferiu os arquivos.

**Solução:**
1. Verificar logs: `adb logcat -d | grep SystemServer`
2. Recompilar e reinstalar: `m framework services && adb sync && adb reboot`

---

## Próximos Passos

Com a estrutura base implementada e validada, prossiga para:

- **[[04-Integração-com-NotificationManagerService.md](https://claude.ai/chat/04-Integra%C3%A7%C3%A3o-com-NotificationManagerService.md)](04-Integração-com-NotificationManagerService.md)** - Modificação do fluxo de notificações para chamar o serviço de resumo