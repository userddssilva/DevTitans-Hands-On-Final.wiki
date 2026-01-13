# Notificações resumidas com LLM

**Nível de Dificuldade:** 10/10

### Team
* Dayvson Silva
* Rebeca Xavier
* Mateus Preste
* Yenin
* Adriano Mourão

### Professor:
* Diogo

### Project
* Project [Link](https://github.com/users/userddssilva/projects/3)

### Conceito

Implementar uma funcionalidade de sistema que resume o conteúdo de notificações recebidas usando um Modelo de Linguagem Grande (LLM) rodando offline no dispositivo. O objetivo é aprimorar a experiência do usuário na central de notificações, oferecendo resumos inteligentes em vez de simples truncagens de texto, com foco total em desempenho e eficiência energética.

### Funcionalidade Principal

- **Resumo Inteligente:** Cada notificação na central de notificações terá duas visualizações. A visualização padrão (recolhida) exibirá um resumo do conteúdo gerado por uma LLM. A visualização expandida (ao tocar para expandir) mostrará o conteúdo original e completo da notificação.
- **Inferencia Offline com TFLite:** A geração dos resumos será feita localmente no aparelho, sem depender de conexão com a internet. Para isso, será utilizado o runtime do **TensorFlow Lite (TFLite)** para executar as inferências, com o objetivo de usar aceleração via GPU para melhor performance.
- **Modelo LLM:** O projeto utilizará um modelo da família Gemma (inicialmente o **Gemma 2B**), otimizado e quantizado para execução em dispositivos móveis.
- **Estratégia de Otimização:** Para minimizar o impacto na bateria e no desempenho do sistema, o serviço de resumo implementará uma estratégia robusta:
    1. **Pré-filtragem:** O serviço irá ignorar notificações que não se beneficiam de um resumo (ex: texto muito curto, apenas emojis, notificações de progresso).
    2. **Sistema de Prioridade:** Apenas notificações de categorias de alta prioridade (ex: mensagens, e-mails) serão candidatas ao resumo imediato.
    3. **Batching (Agrupamento):** Notificações de baixa prioridade poderão ser agrupadas e processadas em lote através do `JobScheduler`, quando o dispositivo estiver em condições ideais (ocioso e/ou carregando).

### Desafios Técnicos Principais

- **Integração do TFLite com Soong:** A escolha pelo TensorFlow Lite em vez do MediaPipe é estratégica. Portar o MediaPipe, um framework com um vasto e complexo grafo de dependências, para o AOSP usando o sistema de build Soong é uma tarefa de altíssima complexidade. Focar em compilar apenas o runtime do TFLite e suas dependências diretas é uma abordagem mais direcionada e viável, embora ainda muito desafiadora.
- **Criação do Serviço de Sistema:** É preciso desenvolver um serviço de sistema robusto, escrito em Java ou C++, que irá hospedar o runtime do TFLite, gerenciar o ciclo de vida do modelo Gemma (carregar e descarregar da memória/GPU) e expor uma API estável (via AIDL/Binder) para o resto do sistema.
- **Interceptação de Notificações:** Uma parte crucial do projeto é a fase de pesquisa. A equipe deve investigar e definir a melhor arquitetura para interceptar ou modificar o fluxo de exibição das notificações. Esta é uma tarefa de alta prioridade que deve ser concluída no início do projeto para guiar a implementação.

### Equipamentos e Software

- Emulador Android (para desenvolvimento inicial)
- Smartphone Motorola G100 (para testes de desempenho e validação em hardware real)

### Camadas do AOSP Envolvidas

- **Framework:** Desenvolvimento do novo serviço de sistema, criação da API de comunicação via Binder e integração com o sistema de notificações existente.
- **Application:** Potencialmente, modificações no `SystemUI` (aplicativo de sistema que controla a interface do usuário, incluindo a central de notificações) para se comunicar com o novo serviço.

### Divisão de Tarefas (Equipe de 5)

1. **Engenheiro de ML e Protótipo (Gradle):**
    - **Responsabilidade:** Validar a tecnologia base antes da integração com o AOSP.
    - **Tarefa:** Criar um aplicativo Android padrão (usando Android Studio/Gradle) que carrega o modelo Gemma 2B `.tflite`. Irá implementar a lógica de resumo e fazer benchmarks de desempenho (latência, uso de memória, aceleração de GPU) no Moto G100. Este protótipo servirá como a "prova de conceito" e a base para a portabilidade.
2. **Engenheiro de Build System (Soong & TFLite):**
    - **Responsabilidade:** Portar as dependências de inferência para o AOSP.
    - **Tarefa:** Focado em uma das tarefas mais difíceis: escrever os arquivos de build `Android.bp` (Soong) necessários para compilar o runtime do TensorFlow Lite e suas dependências como bibliotecas nativas (`.so`) e Java (`.jar`) dentro da árvore de fontes do AOSP.
3. **Engenheiro de Serviço de Sistema (Framework):**
    - **Responsabilidade:** Criar o cérebro da funcionalidade no AOSP.
    - **Tarefa:** Projetar e implementar o novo serviço de sistema. Este serviço irá linkar com as bibliotecas TFLite (compiladas pelo Engenheiro de Build), gerenciar o carregamento do modelo Gemma, e expor uma API via AIDL (ex: `summarizeNotification(Notification n)`) para ser consumida por outros componentes do sistema.
4. **Engenheiro de Integração de Notificações (Framework):**
    - **Responsabilidade:** Conectar o serviço de resumo ao sistema de notificações.
    - **Tarefa:** Sua primeira tarefa é liderar a pesquisa para definir a arquitetura de interceptação/modificação de notificações. Em seguida, irá implementar a lógica "cliente" que chama o serviço de resumo. Será responsável também por implementar as estratégias de otimização (pré-filtragem, priorização e agendamento de tarefas em lote).
5. **Engenheiro de Testes e Desempenho:**
    - **Responsabilidade:** Garantir a estabilidade, eficiência e qualidade da solução final.
    - **Tarefa:** Integrar todos os componentes, gerar os builds do AOSP para o Moto G100 e realizar testes exaustivos. Irá medir o impacto na bateria, o uso de CPU/GPU durante a inferência, o consumo de memória do serviço e a latência de ponta a ponta para a geração de um resumo.