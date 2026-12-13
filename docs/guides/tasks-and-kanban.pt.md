# Tarefas e Kanban

O AssistIO separa duas ideias relacionadas: uma **tarefa** é um trabalho com um objetivo; um **quadro** é como você organiza e acompanha muitos trabalhos. Os dois funcionam juntos.

## Tarefas

Uma tarefa é mais que um prompt. Cada uma carrega:

- Um **objetivo** - o resultado que você quer.
- **Passos** e **checkpoints** pelos quais ela passa.
- **Condições de parada** para saber quando terminou (ou quando perguntar).

Tarefas podem rodar **em segundo plano**: comece uma, mude para outra coisa e volte depois. Enquanto roda, você pode **pausar, retomar ou cancelar** a qualquer momento, e acompanhar tokens, tempo e custo ao vivo.

Para trabalhos maiores, um agente pode **delegar para sub-agentes especializados** e os agentes podem coordenar entre si para chegar a um resultado compartilhado.

**Proveniência:** quando um agente cria uma tarefa ou uma conversa, você vê qual agente criou. Chega de adivinhar de onde veio um trabalho.

## Quadros Kanban

Quadros dão estrutura ao trabalho:

- **Colunas**, **limites de WIP**, **prioridades**, **labels** e **prazos** personalizados.
- Um card pode ser **atribuído a um agente**. Ele assume: usa ferramentas, respeita os limites do quadro e **comenta o resultado no próprio card**.
- Um relatório de conclusão é escrito automaticamente no card quando o trabalho termina.

## Integração com GitHub

Quadros se conectam aos seus repositórios:

- **Sincronize issues e pull requests** para o quadro refletir o estado real do código.
- Deixe o **CI reportar de volta em um card** - um build ou teste pode atualizar o card a que pertence, para o quadro continuar honesto sem atualização manual.

## Como usar juntos

Um fluxo comum:

1. Crie uma tarefa com um objetivo claro.
2. Coloque em um card do quadro para ver onde ela está.
3. Deixe o agente executar; ele move o card e reporta de volta.
4. Revise o diff e o relatório antes de qualquer commit.
