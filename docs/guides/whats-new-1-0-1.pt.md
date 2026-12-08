# Novidades da 1.0.1

A versão 1.0.1 traz modelos locais, uma única configuração para qualquer provedor, ações nativas mais seguras, aprovações mais inteligentes, apps que podem ser exportados e uma experiência mais polida no desktop e no mobile. Tudo abaixo está disponível para todos os usuários - não há planos pagos.

## Assista ao changelog

**Inglês**

@video https://github.com/user-attachments/assets/db3f886d-c7db-4b4e-bc46-a5f0dc3e0b5c poster=https://github.com/user-attachments/assets/7798d943-7c3b-493d-8307-bbd8a2ea83ba

**Português**

@video https://github.com/user-attachments/assets/d52fcabe-0177-444c-860a-b751b27b3657 poster=https://github.com/user-attachments/assets/f78b1d2c-0499-44f2-8040-2dbc8e6738a3

## Rode modelos na sua própria máquina

- **Inferência local integrada.** O AssistIO pode instalar e rodar modelos localmente, com llama.cpp como motor universal, para você trabalhar sem enviar prompts para um provedor na nuvem.
- **Catálogo curado de modelos.** Escolha entre modelos GGUF verificados, cada um com suas quantizações expostas como variantes do mesmo modelo, para escolher o tamanho e a qualidade que cabem no seu hardware sem caçar arquivos soltos.
- **Recomendações para a sua máquina.** O app inspeciona seu hardware e sugere o motor e o modelo certos, incluindo `basalt nvfp4` em GPUs Blackwell.
- **Benchmarks e autoconfiguração.** Os resultados medidos dos backends ficam visíveis no app, e o AssistIO pode se configurar a partir deles.

## Uma única configuração para qualquer provedor

- **Um só fluxo "Adicionar provedor"** para provedores na nuvem, endpoints locais compatíveis com OpenAI e agentes CLI - sem caminhos de configuração fragmentados.
- **Seções de provedor e contas, seletor de modelo e roteamento por servidor** em um só lugar.
- **Segredos por servidor.** Em configurações multi-servidor, as credenciais ficam vinculadas ao servidor certo, e o card mostra de onde o segredo vem.

## Ações nativas, com proteção

O agente agora faz mais sem precisar recorrer a comandos de shell crus:

- **Git e pull requests do GitHub** por ações dedicadas.
- **Acesso ao banco de dados** com allowlist, limites e trilha de auditoria.
- **Ações de agente, configurações e logs do servidor**, incluindo leitura paginada dos logs.
- **Um catálogo do que o agente pode fazer**, agrupado por área, para você ver a superfície completa.

## Aprovações que só interrompem quando importa

- **Juiz de autoaprovação opcional.** Um modelo auxiliar pequeno revisa pedidos de baixo risco e aprova os inofensivos, com o motivo registrado. Escalações que precisam de humano - cofre, e-mail, sequências de vários passos e limites de caminho - sempre perguntam a você.
- **Mais contexto quando você é consultado.** O diálogo de confirmação mostra qual conversa e qual agente estão pedindo a ação.
- **Um desfecho claro se você não responder.** O diálogo informa o que acontece no timeout: aprovar automaticamente quando é seguro, ou expirar sem executar.

## Apps que vão além

- **Um runtime de apps mais seguro.** Apps e widgets rodam em sandbox com permissões explícitas e armazenamento local próprio, para ter o que precisam sem ir além disso.
- **Exportação standalone.** Exporte um app como um pacote assinado que roda sozinho, com as ações de plugin que ele declara e uma assinatura verificável.

## Melhor no mobile

- **Recuperação de travamento.** Um watchdog nativo e um boot seguro fazem o app Android se recuperar de um congelamento em vez de exigir reinstalação.
- **Diagnóstico que chega ao suporte.** O APK envia seus logs para o seu servidor, para que problemas sejam investigados remotamente.

## Uma experiência de desktop mais limpa

- **Nova barra e menu**, abas que permanecem abertas, sidebar agrupada e seleção de workspace por servidor.
- **Badge de servidor** nas linhas da sidebar em configurações multi-servidor, para você sempre saber onde a conversa mora.
- **Prévia de HTML dentro dos cards de arquivo**, abrindo inline.
- **Painéis HTML ricos** podem viver na conversa ou no dock direito, com preferência por dispositivo.
- **Identidade da conversa**: dê um ícone e uma cor de título para cada conversa; os dois ficam salvos e acompanham você entre dispositivos.
- **Mudanças de arquivo agrupadas por turno**, com origem em ferramenta ou script.
- **Proveniência de criação**: veja qual agente criou uma conversa ou uma tarefa.
- **Alertas que acompanham você**: lembretes aparecem no terminal e escalam para o sistema operacional quando o app não está em foco.
- **Encerramento mais limpo**: fechar o app espera o turno atual terminar com calma, com fallback seguro.

## Privacidade e controle

- **Um sanitizador que aprende.** As substituições por dicionário agora melhoram com suas correções de transcrição, para lidar melhor com dados sensíveis ao longo do tempo.
- **Redação antes do envio** e o cofre criptografado continuam valendo para qualquer provedor, na nuvem ou local.
- **Inferência local mantém a inferência local.** Quando você roda um modelo na sua máquina, os prompts não saem dela.

## Mais rápido e mais confiável

- **Conversas longas mais suaves**: menos re-renderizações durante o streaming.
- **Boot mais leve** e carregamento sob demanda de peças opcionais.
- **Verificação de atualizações mais rápida**, com resultados em cache e cooldown para verificações forçadas.
- **Também corrigido**: versões de quatro partes nas atualizações, telas em branco ao trocar de conversa, feedback ao limpar o histórico e rolagem da sidebar.

## Baixe a 1.0.1

Baixe a build da sua plataforma na página de
[Releases](https://github.com/raxiomlab/assistio/releases). Windows, Linux, macOS e Android são todos construídos a partir do mesmo motor.
