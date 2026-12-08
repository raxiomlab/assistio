# Privacidade e segurança

O AssistIO foi construído para que seu histórico, seus segredos e seus arquivos fiquem sob seu controle. Privacidade aqui é uma decisão de projeto, não uma promessa em uma página de política.

## Tudo é local

Conversas, arquivos e memória ficam **na sua máquina** - não no servidor de outra pessoa. O acesso do agente é limitado aos workspaces que você definir explicitamente; ele não toca em nada fora deles.

## Inferência local mantém a inferência local

Com a 1.0.1 você pode **rodar modelos na sua própria máquina**. Quando faz isso, os prompts não saem da máquina - não há provedor no meio.

## Redação automática

Antes de qualquer coisa ser enviada a um provedor, **padrões sensíveis são mascarados automaticamente**: chaves, números de cartão, documentos e IDs pessoais são redigidos para nunca saírem da sua máquina em claro.

O sanitizador também **aprende com suas correções**: quando você ajusta uma substituição em uma transcrição, a regra melhora para a próxima vez. Você pode revisar e simular as substituições antes de enviar.

## Cofre de segredos criptografado

Credenciais ficam em um **cofre criptografado**. Quando o agente precisa de uma, ele referencia o segredo **por nome, sem nunca expor o valor** em um prompt ou transcript.

Em configurações multi-servidor, **os segredos têm escopo por servidor** e o card mostra de onde um segredo vem, para uma credencial de um servidor nunca ser usada em outro por acidente.

## Trilha completa e pesquisável

Toda ação do agente é registrada e visível para você:

- Todo arquivo que ele leu ou alterou.
- Todo comando que ele rodou.
- Toda ferramenta que usou, com a decisão de aprovação que permitiu.

Nada acontece pelas suas costas. Você pode auditar o histórico completo a qualquer momento.

## Aprovação humana por padrão

Ações sensíveis **esperam sua autorização**. Veja [Aprovação de ferramentas](tool-approvals.md) para entender o fluxo e como deixá-lo mais rígido ou mais flexível.

Mesmo com o juiz de autoaprovação opcional, escalações rígidas - cofre, e-mail, sequências de vários passos e limites de caminho - **sempre perguntam a um humano**.

## O que o AssistIO não faz

- Ele **não** mantém seus dados em uma nuvem que você não controla.
- Ele **não** inclui nem vende acesso a modelos - você conecta seu próprio provedor ou roda um modelo localmente, então a relação com esse provedor é sua.
- Ele **não** toma ações arriscadas em silêncio. Se uma ação é sensível, ele pergunta.
