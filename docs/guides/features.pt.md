# Visão geral dos recursos

Tudo abaixo vem no mesmo núcleo local-first - sem complementos, sem recursos presos a um plano pago. Esta página é um mapa do que o AssistIO faz; as páginas linkadas entram em detalhe.

> Novidade na 1.0.1: veja [Novidades da 1.0.1](whats-new-1-0-1.md) para modelos locais, a configuração unificada de provedores, ações nativas, aprovações mais inteligentes e a nova experiência no desktop e no mobile.

## Rode modelos localmente

- **Instale e rode modelos na sua própria máquina**, com llama.cpp como motor universal.
- **Um catálogo curado de GGUF** com fontes verificadas e variantes de quantização, para escolher o tamanho e a qualidade que cabem no seu hardware.
- **Recomendações baseadas na sua máquina**, além de benchmarks publicados e autoconfiguração.
- **Seus prompts ficam locais** quando você escolhe inferência local.

## Converse e itere

- Respostas em streaming em tempo real, token a token, que não congelam enquanto pensam.
- Edite, regenere, ramifique (fork) e rebobine qualquer mensagem.
- Enfileire mensagens enquanto o agente ainda trabalha, em vez de interrompê-lo.
- Títulos automáticos de conversa para o histórico continuar legível.
- Recuperação à prova de fechamento: se o app fechar no meio de uma resposta, ele retoma de onde parou.
- **Aprovações que só interrompem quando necessário**: um juiz opcional revisa pedidos de baixo risco, e o diálogo sempre mostra a conversa e o agente por trás da ação.

## Trabalhe com seus arquivos

- Leia, escreva, mova, renomeie e apague arquivos e pastas.
- Edições pontuais com **diff visual** (`+12 -3`) antes de qualquer mudança.
- Navegador de arquivos e editor de código integrados.
- **Guard de staleness**: o agente relê o arquivo logo antes de editar, então nunca sobrescreve mudanças que não viu.
- Anexe arquivos a qualquer mensagem - arquivos de texto entram no contexto, imagens são entendidas visualmente.
- **Prévias de HTML dentro dos cards de arquivo**, abrindo inline.
- **Painéis HTML ricos** abrem na conversa ou no dock direito, com preferência por dispositivo.
- **Mudanças de arquivo agrupadas por turno**, com origem em ferramenta ou script.

## Rode trabalho de verdade em segundo plano

- Crie tarefas com objetivos, passos, checkpoints e condições de parada.
- Rode em segundo plano, depois pause, retome ou cancele.
- Agentes podem delegar para sub-agentes especializados e coordenar entre si.
- Veja [Tarefas e Kanban](tasks-and-kanban.md).

## Gerencie projetos

- Quadros Kanban com colunas personalizadas, prioridades, labels e prazos.
- Atribua um card a um agente e ele executa o trabalho, depois reporta de volta no card.
- Integração com GitHub: sincronize issues e pull requests, ou deixe o CI reportar de volta em um card.
- **Proveniência de criação**: veja qual agente criou uma conversa ou uma tarefa.

## Construa suas próprias ferramentas

- Conecte **servidores MCP** externos para dar novas capacidades aos agentes.
- Crie plugins personalizados em runtime, sem programar.
- **Ações nativas com proteção**: Git e pull requests do GitHub, acesso ao banco com allowlist e auditoria, e logs do servidor - sem shell cru.
- **Um catálogo do que o agente pode fazer**, agrupado por área, para você auditar a superfície.
- **Sessões de agentes externos**: conecte agentes CLI e navegue pelas sessões deles.
- Importe sua configuração de outras ferramentas (agentes, prompts e conversas).
- Veja [Ferramentas, MCP e plugins](tools-and-plugins.md).

## Lembre e entenda

- Memória persistente: fatos semânticos, episódicos e procedurais, com escopo por conversa, por usuário ou global.
- Um grafo de conhecimento construído automaticamente a partir das suas conversas.
- Anexe pastas locais como base de conhecimento, mantidas atualizadas automaticamente.
- Veja [Memória e conhecimento](memory.md).

## Fique no controle

- Aprovação de ferramentas: você decide quais ações rodam.
- **Um juiz de autoaprovação opcional** para pedidos de baixo risco, com o motivo registrado e escalações rígidas que sempre pedem humano.
- Governança de ferramentas: desligue qualquer ferramenta, com trilha de auditoria completa.
- Privacidade por padrão: dados sensíveis são redigidos antes de sair da sua máquina, e o sanitizador melhora com suas correções.
- **Segredos por servidor** em configurações multi-servidor, com a origem exibida no card.
- Cofre de segredos para credenciais.
- Veja [Aprovação de ferramentas](tool-approvals.md) e [Privacidade e segurança](privacy-and-security.md).

## Deixe do seu jeito

- Vários provedores e modelos de IA, incluindo provedores CLI locais e **inferência local**, por um único fluxo "Adicionar provedor".
- Agentes personalizados com personalidade, instruções e permissões de ferramentas próprias.
- **Identidade da conversa**: dê um ícone e uma cor de título para cada conversa.
- **Apps que podem ser exportados** como pacotes standalone.
- Entrada de voz e narração.
- Paleta de comandos, atalhos de teclado, temas e um sistema de aparência completo.
- Veja [Teclado e aparência](keyboard-and-appearance.md).
