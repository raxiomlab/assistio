# Instalação e primeiro uso

Do zero à sua primeira tarefa delegada em quatro passos. Sem cartão de crédito, sem migração de dados, sem trial escondido.

## 1. Instale

Escolha a plataforma que quiser. Todas compartilham o mesmo motor e os mesmos dados.

- **Desktop** - instale o app e rode tudo localmente, com janelas nativas e múltiplas instâncias.
- **Web** - abra o mesmo workspace em qualquer navegador, sem instalar nada.
- **Android** - instale o app e pareie com o desktop por QR code.

> Os downloads são publicados na página de [Releases](https://github.com/raxiomlab/assistio/releases) deste repositório.

## 2. Conecte um provedor

No primeiro uso, o **assistente de configuração** guia você para adicionar seu primeiro provedor de IA e a chave.

- Traga sua própria chave de um provedor na nuvem que você já usa.
- Aponte o AssistIO para um endpoint local compatível com OpenAI.
- Conecte um agente CLI que você já tem instalado.
- Ou **rode um modelo localmente**: o AssistIO instala um motor local e um modelo curado, recomenda um para o seu hardware e configura tudo para você.

Tudo passa pelo mesmo fluxo **"Adicionar provedor"**, então você pode misturar provedores na nuvem, locais e CLI em um só lugar.

> O AssistIO não inclui acesso a modelos - ele conecta ao provedor que você escolher, e a inferência local fica na sua máquina.

## 3. Crie um workspace

Um workspace é a pasta onde o agente pode trabalhar. É a fronteira dele: ele não toca em arquivos fora dos workspaces que você definir.

## 4. Delegue

Inicie uma conversa e descreva o que quer - ou crie uma **tarefa** para trabalho longo e de vários passos. Tarefas têm objetivos, passos, checkpoints e condições de parada, e podem rodar em segundo plano enquanto você faz outra coisa.

## O que você verá primeiro

Uma primeira sessão típica é assim:

1. Você faz uma pergunta ou descreve um resultado.
2. O agente propõe os passos e começa a usar ferramentas - lendo arquivos, rodando comandos.
3. Antes de qualquer ação sensível, ele **pede aprovação**.
4. Quando edita um arquivo, você vê um **diff visual** (`+12 -3`) antes de salvar.
5. Ele reporta o resultado e o histórico completo do que tocou.

## Próximo

- Veja tudo o que ele faz em [Visão geral dos recursos](features.md).
- Leia os destaques da 1.0.1 em [Novidades da 1.0.1](whats-new-1-0-1.md).
- Entenda o modelo de segurança em [Aprovação de ferramentas](tool-approvals.md) e [Privacidade e segurança](privacy-and-security.md).
