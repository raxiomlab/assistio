# Ferramentas, MCP e plugins

Um agente é tão útil quanto o que ele pode fazer. O AssistIO oferece várias camadas de capacidade - e você fica no controle de todas.

## Ferramentas

Ferramentas são as ações integradas que o agente pode tomar: ler um arquivo, rodar um comando, pesquisar na web, mover coisas e assim por diante. Toda ferramenta é governada:

- **Aprovação** - ações sensíveis perguntam antes de rodar. Veja [Aprovação de ferramentas](tool-approvals.md).
- **Governança** - você pode **desligar qualquer ferramenta permanentemente**, e há uma trilha de auditoria completa de quem mudou o quê e quando.

Você decide a fronteira. O agente trabalha dentro dela.

## Ações nativas, sem shell cru

A 1.0.1 adiciona ações de primeira classe para trabalho que antes caía em comandos de shell:

- **Git e pull requests do GitHub** - opere repositórios e pull requests por ações dedicadas.
- **Acesso ao banco de dados** - consulte e atualize por uma allowlist, com limites e trilha de auditoria.
- **Ações de agente e configurações**, além de **leitura paginada dos logs do servidor**.

Essas ações continuam sendo ferramentas, então as mesmas regras de aprovação e governança valem.

## Um catálogo para auditar

O **catálogo de capacidades** agrupa tudo o que o agente pode fazer por área e origem, para você abrir e ver a superfície completa em vez de adivinhar. É a forma mais rápida de responder "o agente consegue fazer isso, e de onde vem?".

## Servidores MCP

**MCP (Model Context Protocol)** é uma forma aberta de plugar novas capacidades no agente. Conecte um servidor MCP e o agente ganha novas ferramentas - por exemplo, um banco de dados, uma ferramenta de design ou uma API da empresa - sem o AssistIO mudar.

Isso significa que o AssistIO é **extensível sem ser modificado**: as capacidades vêm de servidores que você escolhe conectar.

## Plugins personalizados

Você pode criar suas próprias ferramentas **em runtime, sem programar**. Um plugin é uma capacidade pequena e declarada - ele pode chamar uma API, rodar um prompt ou compor outras capacidades - que aparece ao agente como uma ferramenta normal e governável.

- Crie plugins por um fluxo guiado, não por um editor de código.
- Referencie credenciais guardadas por nome, nunca por valor, para os segredos continuarem escondidos.

## Agentes externos

Se você já usa um agente CLI, pode conectá-lo e **navegar pelas sessões** dele no AssistIO. As sessões ficam listadas em um só lugar, e você retoma a que precisa em vez de caçar no histórico do terminal.

## Traga sua configuração

Você pode **importar sua configuração de outras ferramentas** - agentes, prompts e até conversas - para mudar para o AssistIO sem reconstruir tudo à mão.

## Agentes personalizados

Um **agente personalizado** junta uma personalidade, suas próprias instruções e seu próprio conjunto de ferramentas permitidas. Crie um especialista que só usa as ferramentas de que realmente precisa, e mantenha as arriscadas fora do alcance dele.

Você também pode ver o **histórico de mudanças** na configuração de um agente, para saber o que mudou e quando.
