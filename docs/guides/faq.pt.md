# Perguntas frequentes

Respostas rápidas para as perguntas mais comuns.

## O AssistIO inclui o modelo de IA?

Não. Você **traz seu próprio provedor** e sua chave, conecta um endpoint local ou roda um modelo **na sua própria máquina** com a inferência local integrada. Você paga o provedor diretamente quando usa um.

## Ele consegue rodar modelos localmente?

Sim. O AssistIO instala um motor local e um modelo curado, recomenda um para o seu hardware e configura tudo para você. A inferência local mantém seus prompts na sua máquina. Veja [Novidades da 1.0.1](whats-new-1-0-1.md).

## Onde meus dados ficam?

Na **sua própria máquina**. Conversas, arquivos e memória são locais. O agente só acessa os workspaces que você permitir explicitamente.

## É grátis?

Sim. O AssistIO é **gratuito para usar**. Ele é licenciado, não vendido - veja [Licença](license.md) para os termos exatos.

## Quais plataformas são suportadas?

**Desktop, Web e Android.** Todas rodam o mesmo motor e ficam sincronizadas. Veja [Desktop, Web e Android](platforms.md).

## Onde eu baixo?

Na página de [Releases](https://github.com/raxiomlab/assistio/releases) deste repositório.

## Ele pode editar meus arquivos sem eu perceber?

Não. Ações sensíveis **pedem aprovação primeiro**, e edições de arquivo mostram um **diff visual** antes de salvar. Você também pode desligar qualquer ferramenta permanentemente. Veja [Aprovação de ferramentas](tool-approvals.md).

## Ele envia meus segredos para o provedor de IA?

Foi construído para não enviar. **Padrões sensíveis são redigidos automaticamente** antes de qualquer envio, e credenciais ficam em um **cofre criptografado** referenciado só por nome. Com inferência local, nada sai da máquina. Veja [Privacidade e segurança](privacy-and-security.md).

## Posso estender o que ele faz?

Sim - conecte **servidores MCP** ou **crie plugins personalizados** em runtime sem programar. O AssistIO também tem ações nativas para Git e pull requests do GitHub, acesso a banco com allowlist e logs do servidor. Veja [Ferramentas, MCP e plugins](tools-and-plugins.md).

## Ele lembra coisas entre conversas?

Sim - **memória** escopada e pesquisável e um **grafo de conhecimento**, guardados localmente. Veja [Memória e conhecimento](memory.md).

## Posso exportar um app?

Sim. Apps podem ser exportados como um **pacote standalone** que roda sozinho, com assinatura verificável - veja [Novidades da 1.0.1](whats-new-1-0-1.md).

## O que acontece se o app Android travar?

O app tem um watchdog nativo e um **boot seguro** que o recupera automaticamente, então você não precisa reinstalar. Veja [Desktop, Web e Android](platforms.md).

## Para que serve este repositório?

Este é o **repositório público** do AssistIO: informações do produto, documentação e **releases**. Ele intencionalmente não contém o código-fonte do aplicativo.
