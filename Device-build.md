RouteLLM
Routing to Gemini 3 Flash
Com base no escopo de alta complexidade do seu projeto (Nível 10/10) e no seu papel híbrido como Engenheiro de Build System e Framework, aqui estão as descrições detalhadas para as tarefas solicitadas.

As descrições seguem um padrão técnico adequado para documentação de projetos AOSP, focando em dependências, ferramentas de build e integração de baixo nível.

DEV-1.1: Configurar ambiente AOSP para Moto G100
Descrição:
Esta tarefa consiste na preparação da infraestrutura de desenvolvimento necessária para compilar o Android Open Source Project (AOSP) especificamente para o hardware do Motorola Moto G100 (codinome: nio). O foco é garantir que a máquina de build possua todas as dependências de software, ferramentas de cross-compilation e espaço em disco necessários para um ciclo de build completo.

Subtarefas e Critérios de Aceitação:

Instalação de pacotes essenciais no host (Ubuntu/Debian): git-core, gnupg, flex, bison, build-essential, zip, curl, zlib1g-dev, libncurses5, python3, entre outros.
Configuração da ferramenta repo e inicialização do manifesto do AOSP (versão compatível com o hardware).
Download e configuração das ferramentas de compilação específicas (Toolchains, LLVM/Clang).
Configuração de variáveis de ambiente e cache de compilação (ccache) para otimizar o tempo de rebuild, considerando a complexidade da integração do TFLite.
Verificação de espaço em disco (mínimo 300GB recomendado) e memória RAM/Swap para suportar o sistema de build Soong.
DEV-2.1: Baixar, configurar e instalar o LineageOS no dispositivo
Descrição:
Como o Moto G100 possui drivers proprietários e blobs de hardware complexos, o uso do LineageOS como base é uma estratégia para facilitar o suporte ao hardware (GPU Adreno, sensores, rádio). Esta tarefa envolve a sincronização do código-fonte do LineageOS, a inclusão das árvores de dispositivos (device tree), kernel e blobs proprietários específicos do nio, culminando na geração da primeira imagem funcional.

Subtarefas e Critérios de Aceitação:

Sincronização dos repositórios do LineageOS (ex: lineage-20 ou 21) via repo sync.
Inclusão da device tree (device/motorola/nio), vendor tree (vendor/motorola/nio) e kernel sources (kernel/motorola/sm8250).
Execução do script extract-files.sh (ou uso de repositórios de blobs pré-extraídos) para garantir que bibliotecas de aceleração de hardware (essenciais para a GPU e o TFLite) estejam presentes.
Compilação da imagem utilizando o comando brunch nio.
Realização do unlock do bootloader do Moto G100 e instalação do recovery customizado.
Flash das imagens geradas (system.img, boot.img, vendor.img) e validação do boot bem-sucedido.