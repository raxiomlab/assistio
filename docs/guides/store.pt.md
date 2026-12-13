# Loja: skills, extensões, apps e Forge

A Loja é como você adiciona capacidades ao AssistIO sem editar o app. Ela guarda quatro tipos de recurso:

| Tipo | O que é | Runtime |
|---|---|---|
| **Skill** | Instruções que ensinam ao agente um método repetível. | Nenhum - é orientação. |
| **Extensão** | Pacote declarativo: comandos, presets de agente, prompts, configurações, tema. | Declarativo. |
| **App interno** | Um pequeno app HTML local-first que abre dentro do AssistIO. | View de navegador em sandbox. |
| **Plugin Forge** | Uma ferramenta construída com passos declarativos do Forge. | Passos declarativos. |

Abra a [Loja](store.html).

## Encontre e filtre

- A busca cobre nomes, descrições, tags, publishers e ids, em todos os idiomas publicados.
- **Abas por tipo** restringem a lista a skills, extensões, apps ou plugins Forge.
- **Tags** são multiseleção; selecionar duas mostra recursos que casam com qualquer uma.
- **Somente verificados** esconde recursos da comunidade cuja identidade do publisher não foi checada.
- **Ordene** por destaque, mais novos ou A-Z. "Mais instalados" aparece só quando há contadores de instalação.
- Os filtros ficam na URL (`?q=git&kind=skill`), então uma visão filtrada pode ser compartilhada ou salva.

## Instale

Todo recurso tem um permalink. O fluxo de instalação é deliberadamente explícito:

1. Você clica em **Instalar** (ou abre um permalink de instalação).
2. O navegador pede ao sistema operacional para abrir o AssistIO.
3. O AssistIO baixa o manifesto, verifica o SHA-256 e mostra publisher, versão, origem, permissões e credenciais.
4. Você confirma. Só então os arquivos são gravados e a capacidade é registrada.
5. Você pode desinstalar depois, e toda instalação fica registrada no log de auditoria.

O site não instala nada sozinho. Se o navegador bloquear o link do app, a loja mostra uma folha com **Copiar link de instalação** e **Baixar manifesto**; cole o link em **AssistIO → Loja** ou instale o manifesto manualmente.

> **Verificado** significa que a identidade do publisher foi checada pelos mantenedores. Não é uma auditoria de segurança. Leia as permissões antes de confirmar.

## Exporte um app

Um app interno também pode sair do AssistIO. **Exportar** produz um pacote standalone que roda sozinho, carregando as ações de plugin que o app declara e uma assinatura verificável. O pacote exportado mantém as permissões do app e não precisa da instalação completa do AssistIO para abrir.

## Permissões

Recursos declaram o que precisam, com um motivo para cada item. Os comuns:

| Permissão | O que permite |
|---|---|
| `net.read` | Ler páginas ou respostas de API da rede. |
| `fs.read` | Ler arquivos nos workspaces que você escolher. |
| `fs.write` | Criar ou modificar arquivos. |
| `app.storage` | Guardar dados no sandbox local do app. |
| `clipboard.write` | Copiar texto para a área de transferência. |
| `agents.install` | Adicionar um preset de agente. |
| `ui.theme` | Adicionar um tema que você pode pré-visualizar e remover. |

Credenciais são **referências** para o cofre de segredos, nunca valores no manifesto. Uma chave de API fica criptografada na sua máquina e é referenciada por nome.

## Permalinks e deep links

| Link | Abre |
|---|---|
| `?r=<id>` | A página do recurso. |
| `?r=<id>&install=1` | A página e a folha de instalação do AssistIO. |
| `assistio://install?id=.&type=.&v=.&src=.&sha256=.` | O app diretamente. |

O formato do id é `publisher.kind.slug`, por exemplo `raxiomlab.skill.research-brief`. Ids são permanentes; uma nova versão maior mantém o mesmo id, um recurso diferente ganha um novo.

O mesmo arquivo de catálogo alimenta o site e a loja dentro do app, então um recurso só precisa ser publicado uma vez.

## Publique

Recursos são manifestos JSON públicos no repositório - não uploads.

1. Crie `docs/store/items/<kind>/<slug>/` com `manifest.json` e seus assets.
2. Preencha os dois locales `en` e `pt` quando puder.
3. Rode `node tools/store-build.mjs` para validar e regenerar `docs/store/catalog.json`.
4. Abra um pull request. Os mantenedores revisam o schema, as permissões, os hashes, o licenciamento e a precisão da descrição.
5. Recursos de primeira parte podem ser marcados como **verificados** e **em destaque**.

O contrato completo, incluindo o schema do manifesto, os parâmetros de deep link e o modelo de segurança, está em [`docs/store/README.md`](https://github.com/raxiomlab/assistio/blob/main/docs/store/README.md).

### O que não é aceito

- Segredos, tokens, chaves privadas ou URLs internas.
- Caminhos locais absolutos ou dados de um repositório privado.
- Código executável em uma skill, extensão ou plugin Forge. Eles são declarativos.
- Scripts remotos, trackers ou chamadas de rede em um app que não declarou `net.read`.
- Uma descrição que promete mais do que o recurso faz.

## Por que esse desenho

- **Revisável:** um recurso é um diff pequeno, não um pacote opaco.
- **Cacheável:** o catálogo é estático e funciona offline.
- **Verificável:** todo manifesto e arquivo tem um SHA-256 no catálogo.
- **Explícito:** nada instala sem uma confirmação no app.
- **Local-first:** recursos ficam na sua máquina; o catálogo é a única coisa buscada da web.

## Solução de problemas

**O navegador diz que não consegue abrir o link.**
O AssistIO pode não estar instalado, ou o SO ainda não registrou `assistio://`. Instale ou reabra o app e permita que o navegador o abra. Enquanto isso, use **Copiar link de instalação** e cole em **AssistIO → Loja**.

**A verificação de integridade falhou.**
O download pode ter sido interrompido ou o manifesto foi alterado. Baixe de novo; se persistir, reporte o recurso.

**Um recurso sumiu depois que eu filtrei.**
Limpe as tags e o toggle de verificados; o estado vazio tem um botão **Limpar filtros**. Os filtros ficam na URL.

**Quero remover um recurso.**
Desinstale pelo AssistIO. Se ele foi publicado por outra pessoa e você acha que é inseguro, reporte pelo link de contato no rodapé do site.
