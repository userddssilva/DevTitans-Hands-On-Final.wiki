
# Decisões de Projeto

## Contexto

O **Notification Summarizer Service** é um system service desenvolvido para o AOSP que intercepta notificações e gera resumos do conteúdo utilizando um modelo LLM (Gemma 2B) executando offline via TensorFlow Lite.

---

## 1. Abordagem de Interceptação de Notificações

Durante a análise do `NotificationManagerService`, foram identificadas duas abordagens possíveis para interceptar o fluxo de notificações:

**Opção A - Infraestrutura de Listeners:** Criar uma interface `NotificationInterceptor` com sistema de registro de listeners, permitindo que múltiplos componentes se inscrevam para receber callbacks quando notificações são enfileiradas. Esta abordagem oferece melhor desacoplamento e extensibilidade futura.

**Opção B - Modificação Direta:** Adicionar código diretamente no método `enqueueNotificationInternal()` do `NotificationManagerService` para chamar o serviço de resumo via Binder.

**Decisão tomada: Modificação Direta (Opção B)**

A escolha pela modificação direta foi motivada pelo prazo restrito do MVP. Embora resulte em maior acoplamento de código, esta abordagem permite implementação em aproximadamente 1 dia, contra 2-3 dias necessários para desenvolver toda a infraestrutura de listeners. O código adicionado é isolado em blocos comentados, facilitando eventual refatoração futura para uma arquitetura baseada em listeners.

---

## 2. Arquitetura do Serviço de Resumo

A decisão crítica foi definir se o código de resumo seria integrado ao `NotificationManagerService` existente ou implementado como um system service independente.

**Serviço Integrado:** O código de resumo seria adicionado como métodos privados dentro do `NotificationManagerService`, eliminando overhead de IPC (Inter-Process Communication) e simplificando a implementação.

**Serviço Separado:** Criar um novo system service (`NotificationSummarizerService`) que se comunica com o `NotificationManagerService` via AIDL/Binder.

**Decisão tomada: Serviço Separado**

Três fatores determinaram esta escolha:

1. **Isolamento de falhas:** A inferência de modelos ML pode causar crashes por consumo excessivo de memória ou erros no TFLite. Um serviço separado garante que falhas não derrubem o `NotificationManagerService`, componente crítico do sistema.

2. **Colaboração em equipe:** Com desenvolvimento paralelo (service + TFLite), uma interface AIDL bem definida permite trabalho independente sem conflitos de código.

3. **Reutilização:** Outros componentes do sistema (como SystemUI ou aplicativos privilegiados) podem futuramente utilizar o serviço de resumo através da mesma interface AIDL.

---

## 3. Estratégia de Resumo

Foram consideradas três estratégias para processar notificações:

**Resumo Individual:** Cada notificação é processada independentemente assim que chega ao sistema.

**Resumo Agrupado por Aplicativo:** Notificações do mesmo pacote são acumuladas e processadas em lote após um timeout ou quando atingem um limite de quantidade.

**Resumo Global:** Todas as notificações são agregadas e apresentadas como um único resumo contextual.

**Decisão tomada: Resumo Individual**

Para o MVP, o resumo individual oferece a melhor relação entre complexidade de implementação e experiência do usuário. Esta estratégia:

- Elimina necessidade de filas, timers e lógica de agrupamento
- Fornece feedback imediato ao usuário (notificação já aparece resumida)
- Simplifica debugging, já que cada notificação é processada isoladamente
- Mantém compatibilidade com o modelo de notificações do Android (uma por aplicativo/canal)

A arquitetura não impede evolução futura para agrupamento. A interface AIDL `String summarize(String text)` pode ser estendida com `String summarizeBatch(String[] texts)` sem breaking changes.

---

## 4. Implementação Progressiva com Mock

Devido à complexidade de integração do TFLite no AOSP (compilação de dependências nativas, escrita de arquivos `Android.bp` para o runtime do TFLite), foi adotada uma estratégia de implementação em duas fases:

**Fase 1 - MVP com Mock:** O `NotificationSummarizerService` implementa resumo através de truncagem simples:
```java
return "[RESUMO] " + text.substring(0, Math.min(50, text.length())) + "...";
```

**Fase 2 - Integração TFLite:** Substituição do mock por inferência real do modelo Gemma, mantendo a mesma interface AIDL.

**Decisão tomada: Implementação Progressiva**

Esta abordagem permite:

- **Validação antecipada da arquitetura:** Testa todo o fluxo (interceptação → Binder → modificação da notificação) sem dependência do TFLite
- **Paralelização do trabalho:** Desenvolvimento do service e portabilidade do TFLite ocorrem simultaneamente
- **Isolamento de problemas:** Bugs podem ser atribuídos precisamente à arquitetura do service ou à integração ML
- **Interface estável:** A API AIDL não muda entre fases, reduzindo riscos de integração

---

## 5. Sistema de Filtragem

Para mitigar impacto no desempenho e consumo de bateria, especialmente após integração do TFLite, foi implementado um sistema de pré-filtragem que determina quais notificações devem ser processadas.

**Filtros implementados no MVP:**

- **Comprimento mínimo:** Notificações com menos de 30 caracteres não são resumidas (já são concisas)
- **Conteúdo vazio:** Notificações sem texto (`EXTRA_TEXT`, `EXTRA_TITLE`, `EXTRA_BIG_TEXT`) são ignoradas
- **Origem do sistema:** Notificações de pacotes `android.*` são ignoradas (geralmente são status/progresso)
- **Notificações de progresso:** Notificações contendo `EXTRA_PROGRESS` ou `EXTRA_PROGRESS_MAX` são ignoradas

**Decisão tomada: Filtragem Básica com Expansão Futura**

Os filtros básicos implementados no MVP focam em casos óbvios que não se beneficiam de resumo. Esta base permite expansões futuras sem mudanças arquiteturais:

- **Sistema de prioridades:** Categorizar notificações (`CATEGORY_MESSAGE` > `CATEGORY_EMAIL` > `CATEGORY_PROMO`) para processar mensagens imediatamente e postergar promoções
- **Throttling:** Limitar frequência de resumos por aplicativo (ex: máximo 1 resumo a cada 5 segundos por pacote)
- **Batching via JobScheduler:** Notificações de baixa prioridade podem ser enfileiradas e processadas em lote quando o dispositivo estiver ocioso

A lógica de filtragem está encapsulada no método `shouldSummarizeNotification()`, centralizando decisões e facilitando ajustes futuros.

---

<p align="center">
  <img width="80" height="70" src="https://github.com/user-attachments/assets/bf1d128e-8e0f-4ea4-8d63-8bc63db80f08" />
  <img width="70" height="75" src="https://github.com/user-attachments/assets/9c6641a4-c779-4869-b632-bcd5c58244f7" />
  <img width="80" height="65" src="https://github.com/user-attachments/assets/12be92c0-1db4-432b-a23d-bcf380dbecc9" />
  <img width="80" height="60" src="https://github.com/user-attachments/assets/510cd9f0-d4bc-4767-a76e-9dd703692c70" />
  <img width="80" height="70" src="https://github.com/user-attachments/assets/09f1ee66-1cc9-4a94-ae2f-41b4ae0f69fb" />
</p>