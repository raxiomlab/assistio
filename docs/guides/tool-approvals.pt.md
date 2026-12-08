# Aprovação de ferramentas

O agente pode fazer coisas poderosas. A aprovação de ferramentas é o que mantém esse poder supervisionado: **você decide quais ações realmente rodam.**

## Como a aprovação funciona

Quando o agente quer tomar uma **ação sensível** - rodar um comando, editar um arquivo, chamar uma ferramenta externa - ele não simplesmente faz. Ele mostra a ação e espera por você. Você pode:

- **Aprovar**, para rodar uma vez.
- **Rejeitar**, para o agente ter que seguir outro caminho.

Você sempre vê *o que* está prestes a acontecer antes de acontecer.

## Aprovação é por ferramenta

Cada ferramenta pode ter sua própria política. Uma ferramenta segura e somente leitura pode rodar sem perguntar, enquanto uma destrutiva sempre pergunta. Você ajusta a fronteira em vez de aceitar uma configuração tudo-ou-nada.

## Só interrompe quando importa

A 1.0.1 adiciona um **juiz de autoaprovação opcional**. Um modelo auxiliar pequeno revisa cada pedido e pode aprovar os inofensivos automaticamente, registrando o motivo da decisão. Alguns casos sempre ficam com humano:

- acesso ao cofre e a credenciais;
- envio de e-mail;
- sequências de vários passos;
- atravessar um limite de caminho.

Você pode desligar o juiz e voltar a aprovar tudo manualmente quando quiser.

## Você vê o contexto

O diálogo de confirmação agora mostra **qual conversa e qual agente** estão pedindo a ação. Quando vários agentes trabalham em segundo plano, você sabe exatamente quem está pedindo e onde.

## Se você não responder

O diálogo declara o desfecho desde o início:

- **Aprovar no timeout** quando o pedido é seguro e a automação está ligada.
- **Expirar** sem executar quando o pedido é uma escalação rígida ou o juiz negou.

Não existe execução silenciosa depois de um timeout.

## Diffs visuais antes de editar

Quando o agente edita um arquivo, você não vê só "arquivo alterado". Você vê um **diff** - o que foi adicionado e o que foi removido (`+12 -3`) - para entender a mudança antes de salvar.

Combinado com o **guard de staleness** (o agente relê o arquivo logo antes de editar), isso significa que ele nunca sobrescreve trabalho que não viu.

## Governança de ferramentas

Além das aprovações pontuais, você controla o conjunto de ferramentas:

- **Desligue qualquer ferramenta permanentemente** se nunca quiser que ela seja usada.
- Inspecione uma **trilha de auditoria completa** - quem mudou o status de uma ferramenta e quando.
- Use o **catálogo de capacidades**, agrupado por área, para ver o que o agente pode fazer.

É assim que você dá a um agente capacidade suficiente para ser útil de verdade, mantendo um teto rígido e auditável no que ele pode fazer.
