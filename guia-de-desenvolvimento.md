# Guia do processo de desenvolvimento

> Documento vivo, compartilhado por todos os projetos que o seguem. Os projetos não copiam o guia nem os modelos: apontam para este repositório. Quando uma decisão de um projeto mudar, ela é registrada em um novo ADR do projeto (`docs/adr/`) e no Radar Tecnológico dele, e o guia continua igual.

## Sumário

- [Como usar este guia](#como-usar-este-guia)
- [Práticas transversais](#práticas-transversais)
- [Convenções](#convenções)
- [Visão geral](#visão-geral)
- [Primeira fatia vertical sugerida](#primeira-fatia-vertical-sugerida)
- [Fases](#fases)
  - [0. Repositório, marcos e issues](#0-repositório-marcos-e-issues)
  - [1. Descoberta e concepção](#1-descoberta-e-concepção)
  - [2. Levantamento de requisitos](#2-levantamento-de-requisitos)
  - [3. Design de UX/UI](#3-design-de-uxui)
  - [4. Arquitetura](#4-arquitetura)
  - [5. Planejamento](#5-planejamento)
  - [6. Fundação do repositório](#6-fundação-do-repositório)
  - [7. Backend (apps/api)](#7-backend-appsapi)
  - [8. Mobile (apps/mobile)](#8-mobile-appsmobile)
  - [9. Qualidade e testes](#9-qualidade-e-testes)
  - [10. CI/CD](#10-cicd)
  - [11. Infraestrutura e deploy](#11-infraestrutura-e-deploy)
  - [12. Release](#12-release)
  - [13. Observabilidade e operação](#13-observabilidade-e-operação)
  - [14. Manutenção e evolução](#14-manutenção-e-evolução)
- [Índice de documentos](#índice-de-documentos)
- [Referências](#referências)

## Como usar este guia

- **Todo projeto começa pela [fase 0](#0-repositório-marcos-e-issues)**: criar o repositório remoto, os marcos e uma issue por fase. Nenhum documento do projeto, nem mesmo o briefing, é produzido antes disso.
- As fases **não são uma cascata**. As fases 1 a 6 preparam o terreno. Depois disso, o trabalho segue em ciclos curtos, e cada ciclo entrega uma **fatia vertical**: API + app + testes + documentação + deploy.
- Cada fase tem uma lista de arquivos (📁) com o que produzir e onde guardar no repositório do projeto. Os caminhos seguem a [estrutura de referência](#estrutura-do-repositório). Se o projeto adotar outra estrutura, registre a escolha em um ADR do projeto, com a correspondência entre os caminhos deste guia e os do projeto.
- **Este guia descreve o processo, não as decisões.** Toda escolha relevante (stack, estrutura, banco, autenticação, hospedagem…) vira um ADR em `docs/adr/`. O guia não cita ADRs: a tabela "Já adotadas" do Radar Tecnológico do projeto liga cada tecnologia em uso ao ADR que a decidiu. Assim, quando uma decisão mudar, só o radar precisa ser atualizado, e o guia continua valendo.
- **O guia não cita ferramentas nem bibliotecas.** Ele cita só padrões de mercado (normas, especificações, boas práticas). As exceções são a convenção de diagramas (Mermaid) e os destinos em `.github/`, porque os modelos de PR e de issue estão no formato do GitHub. Onde uma escolha de ferramenta é necessária, a fase diz onde registrá-la: em um ADR, se for uma decisão de arquitetura, ou no próprio documento da fase. As alternativas de cada escolha ficam no Radar Tecnológico do projeto ([modelo](templates/radar-tecnologico.md)), que serve de ponto de partida para a seção "Opções consideradas" do ADR.
- Os modelos de documentos ficam na pasta [`templates/`](templates/) deste repositório (📄) e só vão para o projeto quando o documento é criado. Para criar um documento, abra o modelo, copie o conteúdo para o destino indicado na fase e preencha. As instruções de cada modelo ficam em comentários (`<!-- -->`), que o GitHub esconde na visualização normal: abra o modelo na visão **Code** ou **Raw** para vê-las. O comentário do topo diz também em qual modelo de mercado ele se baseia. O [índice de documentos](#índice-de-documentos) reúne todos em uma tabela.
- Se o destino citado no comentário de um modelo for diferente do caminho que o projeto adotou em ADR, vale o do projeto.
- Os checklists das fases não são marcados aqui. Na fase 0, cada fase de 1 a 13 vira uma issue do projeto, com o checklist copiado, e o andamento é marcado nela.
- **O trabalho é orientado a tarefas.** Uma tarefa é um item do checklist de uma issue de fase, ou uma issue própria, como as de histórias e de bugs, que pode ser uma sub-issue. Cada tarefa é entregue em um único commit, numa branch e num PR só dela. O trabalho anda uma tarefa por vez: a próxima só começa quando o responsável pelo projeto pede. Depois do merge, a tarefa é marcada como concluída também no repositório remoto, e a issue de fase fecha quando todos os itens do checklist estão marcados, como diz a [fase 0](#0-repositório-marcos-e-issues).
- A [Definition of Done](#definition-of-done) vale para toda tarefa, em qualquer fase.
- **Cliente ou responsável pelo produto** é quem pede o produto e aprova o resultado. Em um projeto contratado, é o cliente. Em um projeto interno ou próprio, é quem responde pelo produto, que pode ser você. No diagrama da visão geral, ele aparece só como "cliente". Os itens marcados com "se houver cliente" só valem para projetos contratados.
- Cada aprovação fica registrada no histórico de versões do documento aprovado, com quem aprovou e a data. A aprovação de uma versão do app fica no checklist de release.

## Práticas transversais

- **Docs-as-code:** a documentação vive no repositório e muda no mesmo PR que o código.
- **Segurança desde o início (shift-left):** pense em ameaças na arquitetura, não só antes do release.
- **Fatias verticais:** entregue uma funcionalidade pequena de ponta a ponta em vez de "todo o backend" e depois "todo o app".
- **Passos pequenos:** commits e PRs pequenos são mais fáceis de revisar e de reverter.

## Convenções

### Estrutura do repositório

Os caminhos deste guia supõem um monorepo com o backend, o app mobile e um pacote de domínio compartilhado entre os dois. O pacote compartilhado só existe se a API e o app usarem a mesma linguagem. Se não usarem, o que os dois compartilham é o contrato OpenAPI, e as regras de domínio ficam dentro da API. A estrutura definitiva é decidida em ADR na fase 4. Esta é a estrutura de referência:

```
projeto/
├── apps/
│   ├── api/               # backend
│   └── mobile/            # app mobile
├── packages/
│   └── domain/            # tipos, validações e regras de negócio puras, sem dependência de framework
├── docs/
│   ├── product/           # briefing, visão, personas, concorrentes, roadmap
│   ├── requirements/      # user stories, regras de negócio, requisitos não funcionais
│   ├── design/            # especificação de UX/UI e link do protótipo
│   ├── architecture/      # documento de arquitetura, ameaças, radar, estratégia de testes
│   ├── adr/               # Architecture Decision Records
│   ├── api/               # contrato OpenAPI
│   ├── release/           # política de privacidade, termos, checklist de cada versão
│   ├── operations/        # SLOs, runbooks/ e postmortems/
│   ├── retrospectives/    # retrospectivas de cada marco
│   └── glossary.md        # glossário do domínio
├── infra/                 # banco local, infraestrutura como código
├── .github/
│   ├── workflows/         # CI/CD
│   ├── ISSUE_TEMPLATE/    # modelo de bug (opcional: pode vir do repositório .github da conta)
│   └── pull_request_template.md  # opcional, pelo mesmo motivo
└── README.md              # visão geral, como rodar o projeto e link para este guia
```

Duas regras valem para qualquer variação dessa estrutura: `packages/` nunca importa nada de `apps/`, e a documentação em `docs/` muda no mesmo PR que o código que ela descreve.

### Branches

- Trunk-based: a `main` está sempre pronta para deploy.
- Branches curtas: `feat/criar-tarefa`, `fix/prazo-no-fuso-errado`, `docs/adr-banco`.

### Commits (Conventional Commits)

```
feat(api): cria endpoint de criação de tarefas
fix(mobile): corrige a exibição de prazos no fuso do usuário
docs(adr): registra a escolha do banco de dados
chore: atualiza dependências
```

Tipos mais usados: `feat`, `fix`, `docs`, `test`, `refactor`, `chore`, `ci`. O escopo é o pacote: `api`, `mobile`, `domain`, `adr`.

**Pausa antes do commit:** antes de cada commit, há uma pausa para o responsável pelo projeto conferir tudo o que foi criado, alterado e removido, com a lista de arquivos e o diff de cada um. O commit só é feito depois dessa conferência, mesmo quando a mudança foi preparada por outra pessoa ou gerada por uma ferramenta. A revisão do PR continua valendo, mas acontece tarde: até lá, a mudança já está no histórico e no repositório remoto, e um arquivo errado, um segredo ou um dado pessoal fica difícil de tirar.

**Propostas validadas antes do commit:** quando um documento traz uma proposta, isto é, uma decisão que cabe ao cliente ou ao responsável pelo produto e que ele ainda não tomou, ela é apresentada e validada com ele antes do commit. Nenhum documento entra no repositório com pontos a validar: a decisão já vem escrita no texto, com a origem registrada (por exemplo, "Validação de AAAA-MM-DD"). Validar depois do commit obriga a reescrever arquivos já revisados e deixa no histórico regras que ninguém decidiu. A aprovação do documento continua sendo um passo à parte: ela confere o conjunto, e não decide pontos soltos.

### Rastreabilidade

Todo requisito tem um identificador permanente, que nunca é reaproveitado: `US-NNN` para histórias, `RN-NN` para regras de negócio e `RNF-NN` para requisitos não funcionais. Os identificadores ligam os artefatos entre si:

- histórias citam as regras de negócio e os requisitos não funcionais que aplicam;
- PRs citam as histórias e as regras que implementam, na seção "Por quê" do modelo de PR;
- testes citam, no nome ou na descrição, a história ou a regra que verificam (ex.: um teste chamado "RN-01: marca como atrasada a tarefa com prazo vencido");
- commits podem citar o identificador no rodapé da mensagem, como prevê o Conventional Commits (ex.: `Refs: US-001`).

Assim dá para seguir um requisito da especificação até o código e os testes, e saber o que é afetado quando ele muda.

### Diagramas

Diagramas são escritos em Mermaid, dentro dos próprios documentos. Assim ficam versionados junto do texto e aparecem renderizados no GitHub e na maioria dos editores de código.

### Definition of Done

Uma tarefa só está pronta quando:

- [ ] Os critérios de aceite foram atendidos
- [ ] Há testes, e eles passam no CI
- [ ] A análise estática (lint e, se a linguagem tiver, verificação de tipos) está sem erros
- [ ] A documentação foi atualizada (OpenAPI, ADR, README, se for o caso)
- [ ] O PR foi revisado e entrou na `main`
- [ ] A mudança está em staging e foi verificada

## Visão geral

```mermaid
%%{init: {"layout": "dagre", "look": "classic", "themeCSS": ".node .nodeLabel {display: block; width: 190px; height: 72px}", "flowchart": {"wrappingWidth": 300, "padding": 8, "nodeSpacing": 14, "rankSpacing": 20, "subGraphTitleMargin": {"top": 8, "bottom": 30}}}}%%
%% O themeCSS dá o mesmo tamanho a todos os cartões: cada um tem três linhas curtas, separadas por <br/>.
%% Os cartões "vazio" só alinham as colunas, e as colunas são declaradas de trás para frente para a ordem sair certa no desenho.
flowchart LR
    subgraph S6["12 a 14. Publicação e operação"]
        direction TB
        F1("<b>Homologação</b><br/>O cliente aprova<br/>antes de publicar")
        F2("<b>Release</b><br/>Lojas, privacidade<br/>e termos de uso")
        F3("<b>Observabilidade</b><br/>Erros, métricas<br/>e SLOs")
        F4("<b>Manutenção e evolução</b><br/>Bugs, feedback<br/>e retrospectivas")
        F5("&nbsp;<br/>&nbsp;<br/>&nbsp;"):::vazio
        F1 ~~~ F2 ~~~ F3 ~~~ F4 ~~~ F5
    end
    subgraph S5["7 a 11. Construção"]
        direction TB
        E1("<b>Backend e mobile</b><br/>Código da fatia,<br/>de ponta a ponta")
        E2("<b>Testes</b><br/>Critérios de aceite<br/>viram casos de teste")
        E3("<b>PR e revisão</b><br/>Definition of Done<br/>conferida")
        E4("<b>CI/CD e deploy</b><br/>Staging a cada merge<br/>na main")
        E5("&nbsp;<br/>&nbsp;<br/>&nbsp;"):::vazio
        E1 ~~~ E2 ~~~ E3 ~~~ E4 ~~~ E5
    end
    subgraph S4["4 a 6. Técnico e planejamento"]
        direction TB
        D1("<b>Arquitetura e stack</b><br/>Como o sistema se<br/>divide, em ADRs")
        D2("<b>Modelo de dados e API</b><br/>Diagrama ER e<br/>contrato OpenAPI")
        D3("<b>Integrações e LGPD</b><br/>Sistemas externos, dados<br/>pessoais e ameaças")
        D4("<b>Estimativa e roadmap</b><br/>Esforço, marcos<br/>e prioridades")
        D5("<b>Fundação do repositório</b><br/>Projeto pronto<br/>para desenvolver")
        D1 ~~~ D2 ~~~ D3 ~~~ D4 ~~~ D5
    end
    subgraph S3["3. UX/UI"]
        direction TB
        C1("<b>Fluxos e navegação</b><br/>Mapa das telas e dos<br/>caminhos entre elas")
        C2("<b>Wireframes</b><br/>Telas simples, para<br/>discutir a estrutura")
        C3("<b>Protótipo navegável</b><br/>O cliente valida telas,<br/>não texto")
        C4("<b>Design system</b><br/>Cores, tipografia<br/>e componentes")
        C5("<b>Teste de usabilidade</b><br/>Com 3 a 5 pessoas e<br/>revisão de acessibilidade")
        C1 ~~~ C2 ~~~ C3 ~~~ C4 ~~~ C5
    end
    subgraph S2["2. Requisitos"]
        direction TB
        B1("<b>Levantamento</b><br/>Entrevistas e lista<br/>de necessidades")
        B2("<b>Requisitos e regras</b><br/>RNF, regras de negócio<br/>e glossário")
        B3("<b>Épicos e user stories</b><br/>Com critérios de aceite<br/>(Dado/Quando/Então)")
        B4("<b>Priorização e MVP</b><br/>O que entra na<br/>primeira versão")
        B5("&nbsp;<br/>&nbsp;<br/>&nbsp;"):::vazio
        B1 ~~~ B2 ~~~ B3 ~~~ B4 ~~~ B5
    end
    subgraph S1["1. Descoberta"]
        direction TB
        A1("<b>Briefing</b><br/>Quem pede, o que quer,<br/>prazo e orçamento")
        A2("<b>Documento de Visão</b><br/>Problema, público-alvo,<br/>negócio e métricas")
        A3("<b>Personas e pesquisa</b><br/>Quem usa e o que já<br/>existe no mercado")
        A4("<b>Escopo e proposta</b><br/>O que entra e o que<br/>fica fora do projeto")
        A5("&nbsp;<br/>&nbsp;<br/>&nbsp;"):::vazio
        A1 ~~~ A2 ~~~ A3 ~~~ A4 ~~~ A5
    end
    subgraph S0["0. Repositório"]
        direction TB
        P1("<b>Repositório remoto</b><br/>Vazio, com nome e<br/>visibilidade decididos")
        P2("<b>Marcos e issues</b><br/>Uma issue por fase,<br/>com o checklist")
        P3("<b>Primeiro commit</b><br/>README mínimo, com<br/>o link para o guia")
        P4("<b>Proteção da main</b><br/>Daqui em diante,<br/>tudo entra por PR")
        P5("&nbsp;<br/>&nbsp;<br/>&nbsp;"):::vazio
        P1 ~~~ P2 ~~~ P3 ~~~ P4 ~~~ P5
    end
    S0 --> S1 --> S2 --> S3 --> S4 --> S5 --> S6
    S6 ---->|próxima fatia| S5

    classDef default fill:#c2c2c2,stroke:#a8a8a8,color:#1b1b1b
    classDef vazio fill:none,stroke:none
    classDef coluna fill:none,stroke:#808080,stroke-width:2px
    class S0,S1,S2,S3,S4,S5,S6 coluna
```

Cada coluna é uma fase ou um grupo de fases, com a mesma numeração da seção [Fases](#fases), e cada cartão corresponde a um ou mais itens dessas fases. As cinco primeiras colunas preparam o projeto, e as duas últimas formam o ciclo de entrega, que se repete a cada fatia vertical. As setas mostram a ordem em que o trabalho começa, e não etapas fechadas: dá para voltar a uma fase anterior sempre que algo mudar. Se uma fase deste guia ganhar ou perder uma etapa, o diagrama muda no mesmo PR.

## Primeira fatia vertical sugerida

Comece depois de concluir as fases 1 a 6. A primeira fatia é a primeira volta do ciclo de entrega mostrado no diagrama da visão geral. Escolha a funcionalidade mais simples que ainda atravesse todas as camadas. Num app de lista de tarefas, por exemplo, seria **"Criar e listar tarefas"**, sem autenticação no primeiro momento:

1. User story e critérios de aceite em `docs/requirements/`
2. Tipo `Task` e regras de validação em `packages/domain` (ou no domínio da API, se não houver pacote compartilhado), com testes
3. Módulo `tasks` na API: entidade, migração, `POST /tasks` e `GET /tasks`
4. Tela de lista e formulário de criação no app
5. Teste de ponta a ponta da API e um teste de ponta a ponta no app
6. Pipeline de CI rodando tudo
7. Deploy em staging

---

## Fases

### 0. Repositório, marcos e issues

**Objetivo:** deixar prontos o repositório remoto e o acompanhamento das fases antes de qualquer documento. Nenhum documento do projeto, nem mesmo o briefing, é produzido antes desta fase. Ela não vira issue: é ela que cria as issues das fases 1 a 13.

1. Decida o nome e a visibilidade do repositório (público ou privado).
   - O nome pode ser provisório: a plataforma redireciona o endereço antigo quando o repositório é renomeado.
   - A visibilidade vem antes de tudo porque define o que os documentos podem conter. O [modelo de briefing](templates/briefing.md) já pede que um repositório público não traga valores, dados de contato nem informações confidenciais.
2. Crie o repositório remoto vazio, sem README nem licença gerados pela plataforma, e o repositório local ligado a ele, na branch `main`.
3. Crie dois marcos (milestones), sem data:
   - "Preparação", com a descrição "Fases 1 a 6 do Engineering Handbook. Resultado: o projeto pronto para a primeira fatia vertical."
   - "MVP", com a descrição "Resultado: o escopo do MVP do Documento de Visão (docs/product/visao.md) publicado nas lojas. A estimativa vem do roadmap, na fase 5."

   O marco "MVP" espelha o marco do roadmap. Se o roadmap da fase 5 definir outros marcos, os do repositório remoto mudam junto.
4. Crie uma issue por fase, da 1 à 13, uma de cada vez e em ordem, para a fase N ficar com o número #N. Os marcos não consomem números, mas issues e PRs compartilham a numeração: por isso as issues vêm antes de qualquer PR.
   - Título: `Fase N: <nome da fase no guia>`, sem crases (ex.: "Fase 7: Backend (apps/api)").
   - Corpo: a primeira linha é `Checklist da [fase N do guia de desenvolvimento](<link para a seção da fase>), copiado sem alterações. A issue fecha quando todos os itens estiverem marcados.` Em seguida vem a seção inteira da fase, copiada do guia sem alterações, do "Objetivo" ou do "Entregável principal" até o fim da seção. Os links relativos do guia viram links absolutos para o commit do guia que o projeto vai seguir.
   - Marco: as fases 1 a 6 vão para "Preparação", e as fases 7 a 13, para "MVP".
   - Nenhum item está feito ainda, então todos entram desmarcados. A exceção é um item que já se sabe que não se aplica: ele entra marcado e riscado, com o motivo: `- [x] ~~<texto do item>~~ (não se aplica: <motivo>)`. Exemplo: a proposta comercial num projeto sem cliente, com o motivo "projeto sem cliente".
   - A fase 14 não vira issue, porque é contínua. Bugs e dívidas técnicas viram issues quando aparecem, os bugs com o [modelo de relato de bug](templates/bug-report.md). A retrospectiva de cada marco vira uma issue no fim dele.
5. Faça o primeiro commit e o push direto na `main`, com um `README.md` mínimo.
   - O README traz o nome do projeto, uma frase sobre o que ele é e o link para o guia, fixado no commit que o projeto vai seguir.
   - É o único commit fora de um PR, porque um repositório remoto vazio não tem branch de base para abrir um PR.
   - A mensagem segue o [Conventional Commits](#commits-conventional-commits) e cita no rodapé a issue da fase 6, onde o README está listado. Exemplo: `docs: cria o README com o link para o guia`, com `Refs: #6` no rodapé.
6. Logo depois do push, proteja a `main`. É um item da fase 6, adiantado:
   - exija PR para entrar na `main`, sem exigir aprovação: num projeto individual, a plataforma não deixa ninguém aprovar o próprio PR, e vale a autorrevisão que a fase 9 já prevê;
   - bloqueie o force push e a exclusão da branch;
   - não abra exceção para ninguém, nem para administradores.

   Depois, na issue da fase 6, marque esse item e transforme o caminho `README.md` em link, conforme a regra abaixo.
7. Só então começa a fase 1. O briefing e todos os documentos seguintes entram por branch e PR.
8. Ficam para depois: o quadro de tarefas, que é criado na fase 5, e as labels, que entram quando surgirem as issues das histórias.

**Como as issues de fase são mantidas depois:**

- Toda mudança entra por PR, preenchido com o [modelo de PR](templates/pull-request.md). O PR fica no marco da fase. Quando ele conclui o último item da issue, leva "Closes #N" na seção "Por quê".
- Cada item do checklist é entregue em um único commit, num PR só dele. Se a revisão pedir ajustes, eles entram em novos commits no mesmo PR, e o merge por squash mantém um único commit do item na `main`.
- Uma tarefa só está concluída depois do merge do PR que a entrega, como pede a [Definition of Done](#definition-of-done). O merge fecha a issue, mas não marca o item no checklist: marque o item à mão logo depois do merge.
- Uma tarefa que é uma issue ou sub-issue própria fecha com o merge do PR que leva "Closes #N". Uma tarefa que não passa por PR, como uma configuração na plataforma, é marcada ou fechada assim que é feita.
- Quando um PR cria um arquivo listado em "Arquivos" numa issue de fase, o caminho vira um link para o arquivo na `main`, nesse mesmo momento. Caminhos de arquivos que ainda não existem ficam sem link, para não dar erro 404.

### 1. Descoberta e concepção

**Objetivo:** saber qual problema o app resolve e para quem, antes de escrever código.

**Entregável principal: o Documento de Visão.** É o primeiro documento técnico do projeto. Ele define o problema, para quem é o produto, como ele se sustenta e os limites do escopo, e serve de base para os requisitos, a arquitetura e os ADRs. Ele não traz requisitos detalhados nem planejamento. O ponto de partida é o briefing, que registra o pedido como ele foi feito.

- [ ] Briefing com o cliente ou responsável pelo produto: quem pede, o que quer, prazo e orçamento ([modelo](templates/briefing.md))
- [ ] Documento de Visão escrito, com o problema, o público-alvo, o modelo de negócio e as métricas de sucesso ([modelo](templates/documento-de-visao.md))
- [ ] Personas e pesquisa de mercado, na visão: quem usa e o que já existe
- [ ] Escopo do MVP, na visão: o que entra e o que fica fora
- [ ] Proposta com escopo, prazo e preço aceita (se houver cliente). O prazo e o preço partem de uma estimativa inicial, revista na fase 5
- [ ] Documento de Visão aprovado pelo cliente ou responsável pelo produto antes de começar os requisitos

📁 **Arquivos:**

- Briefing: `docs/product/briefing.md`
- Documento de Visão: `docs/product/visao.md`
- Personas e análise de concorrentes (só se a seção crescer demais na visão): `docs/product/personas.md` e `docs/product/concorrentes.md`, com o link na visão

A proposta fica fora do repositório, junto do contrato, porque traz preço e condições comerciais.

📄 **Modelos:**

- Briefing: [`briefing.md`](templates/briefing.md)
- Documento de Visão: [`documento-de-visao.md`](templates/documento-de-visao.md)

### 2. Levantamento de requisitos

**Objetivo:** transformar a visão em requisitos verificáveis.

**Entregável principal: a Especificação de Requisitos.** Ela detalha o que foi definido no Documento de Visão: o que o sistema deve fazer (requisitos funcionais), com que qualidade (requisitos não funcionais) e sob quais regras de negócio. Nas metodologias tradicionais, esse documento se chama ERS (Especificação de Requisitos de Software) e segue a norma ISO/IEC/IEEE 29148. Aqui ele usa o formato ágil, com user stories e critérios de aceite, e fica organizado em uma pasta em vez de um arquivo único, porque cresce ao longo do projeto. Cada requisito recebe um identificador, conforme a convenção de [rastreabilidade](#rastreabilidade).

- [ ] Levantamento: conversas com o cliente e com usuários, análise dos sistemas e documentos atuais, e uma primeira lista de necessidades, que serve de rascunho do índice da especificação
- [ ] Regras de negócio ([modelo](templates/regras-de-negocio.md))
- [ ] Requisitos não funcionais ([modelo](templates/requisitos-nao-funcionais.md))
- [ ] Glossário do domínio ([modelo](templates/glossario.md))
- [ ] Índice da especificação, com as histórias organizadas por épico ([modelo](templates/indice-de-requisitos.md))
- [ ] Requisitos funcionais como user stories, cada uma com critérios de aceite no formato Dado / Quando / Então ([modelo](templates/user-story.md))
- [ ] Histórias priorizadas com MoSCoW no índice, para definir o que entra na primeira versão (MVP)
- [ ] Especificação revisada contra o Documento de Visão: tudo o que está no escopo do MVP tem histórias, e nenhuma história está fora do escopo
- [ ] Especificação aprovada pelo cliente ou responsável pelo produto

📁 **Arquivos:**

- Índice da especificação: `docs/requirements/README.md`
- User stories, uma por arquivo: `docs/requirements/historias/US-NNN-titulo-curto.md`
- Regras de negócio: `docs/requirements/regras-de-negocio.md`
- Requisitos não funcionais: `docs/requirements/requisitos-nao-funcionais.md`
- Glossário: `docs/glossary.md`

📄 **Modelos:**

- Índice da especificação (`README.md`): [`indice-de-requisitos.md`](templates/indice-de-requisitos.md)
- User story, com um exemplo de critério de aceite em Gherkin: [`user-story.md`](templates/user-story.md)
- Regras de negócio: [`regras-de-negocio.md`](templates/regras-de-negocio.md)
- Requisitos não funcionais: [`requisitos-nao-funcionais.md`](templates/requisitos-nao-funcionais.md)
- Glossário: [`glossario.md`](templates/glossario.md)

### 3. Design de UX/UI

**Objetivo:** validar as telas antes de implementá-las.

**Entregável principal: a Especificação de UX/UI**, junto com o protótipo navegável. O protótipo mostra as telas; a especificação guarda no repositório os fluxos, o mapa de navegação, o inventário de telas, o design system, os critérios de acessibilidade e o resultado das validações.

- [ ] Fluxos de usuário (ex.: onboarding e os fluxos principais do MVP)
- [ ] Mapa de navegação: todas as telas e os caminhos entre elas
- [ ] Wireframes: telas simples, sem cor, para discutir a estrutura
- [ ] Protótipo navegável, com a ferramenta e o link registrados na especificação
- [ ] Protótipo validado pelo cliente ou responsável pelo produto. É a etapa-chave da fase: quem não é técnico avalia melhor uma tela do que um texto
- [ ] Design system: tokens (cores, tipografia, espaçamento) e componentes base
- [ ] Revisão de acessibilidade: contraste, área de toque, leitor de tela
- [ ] Teste rápido de usabilidade com 3 a 5 pessoas

📁 **Arquivos:**

- Especificação de UX/UI: `docs/design/especificacao-de-ux.md`

O protótipo fica na ferramenta de prototipação, fora do repositório, com o link na especificação.

📄 **Modelo:** [`especificacao-de-ux.md`](templates/especificacao-de-ux.md)

### 4. Arquitetura

**Objetivo:** tomar as decisões estruturais e registrá-las.

**Entregáveis principais: o Documento de Arquitetura e o Modelo de Ameaças**, além dos ADRs e do contrato da API. O Documento de Arquitetura reúne os diagramas C4 (seções 3 e 5), as integrações (seção 3), o modelo de dados (seção 8) e o índice dos ADRs (seção 9). O Modelo de Ameaças registra a análise de segurança. O Radar Tecnológico reúne as opções de cada decisão ainda em aberto.

- [ ] Stack tecnológica definida, em ADR
- [ ] Organização do repositório e estrutura de pastas definidas, em ADR
- [ ] Radar Tecnológico criado, com as opções de cada decisão ainda em aberto
- [ ] Diagramas C4 de contexto e de containers
- [ ] Estilo arquitetural do backend, em ADR
- [ ] Banco de dados e forma de acesso a ele (ORM, query builder ou SQL direto), em ADR
- [ ] Modelo de dados (diagrama ER)
- [ ] Contrato da API em OpenAPI. Decidir em ADR entre *design-first* (escrever o contrato antes) e *code-first* (gerar o contrato a partir do código)
- [ ] Integrações com sistemas externos: o que cada uma envia e recebe, limites de uso, custo e o que acontece quando ela falha
- [ ] Dados pessoais mapeados conforme a LGPD: quais são coletados, finalidade, base legal e tempo de guarda. O mapa já é a seção 2 da Política de Privacidade, concluída na fase 12
- [ ] Estratégia de autenticação, em ADR
- [ ] Estratégia offline e de sincronização (se for requisito)
- [ ] Modelagem de ameaças: OWASP API Security Top 10 e OWASP MASVS (mobile)
- [ ] Um ADR para cada outra decisão relevante que surgir

📁 **Arquivos:**

- Documento de Arquitetura: `docs/architecture/arquitetura.md`
- Modelo de Ameaças: `docs/architecture/modelo-de-ameacas.md`
- Radar Tecnológico: `docs/architecture/radar-tecnologico.md`
- ADRs, um por decisão: `docs/adr/NNNN-titulo-curto.md`
- Contrato da API: `docs/api/openapi.yaml`
- Mapa de dados pessoais: seção 2 de `docs/release/politica-de-privacidade.md`

📄 **Modelos:**

- Documento de Arquitetura: [`documento-de-arquitetura.md`](templates/documento-de-arquitetura.md)
- Modelo de Ameaças: [`modelo-de-ameacas.md`](templates/modelo-de-ameacas.md)
- ADR: [`adr.md`](templates/adr.md)
- Radar Tecnológico: [`radar-tecnologico.md`](templates/radar-tecnologico.md)
- Contrato da API: [`openapi.yaml`](templates/openapi.yaml)
- Política de Privacidade (só a seção 2 nesta fase): [`politica-de-privacidade.md`](templates/politica-de-privacidade.md)

### 5. Planejamento

**Entregável principal: o Roadmap**, no formato Now-Next-Later. O roadmap mostra a direção do produto; o quadro de tarefas acompanha a execução.

- [ ] Método de trabalho definido (ex.: Kanban, que funciona bem para quem trabalha sozinho ou em time pequeno)
- [ ] Quadro de tarefas com as colunas Backlog → Pronto → Em andamento → Em revisão → Feito, com a ferramenta registrada no radar
- [ ] Esforço das histórias do MVP estimado, em tamanho relativo (ex.: P, M e G ou story points)
- [ ] Roadmap por marcos (MVP, v1, v2…), com a estimativa de cada um. Data prevista só nos marcos que forem um compromisso real
- [ ] Marcos do repositório remoto iguais aos marcos do roadmap
- [ ] Prazo e preço da proposta revistos com a nova estimativa (se houver cliente)
- [ ] Cada item do quadro ligado a uma user story de `docs/requirements/` pelo identificador (`US-NNN`)

📁 **Arquivos:**

- Roadmap: `docs/product/roadmap.md`

O quadro de tarefas fica na ferramenta de gestão de tarefas, fora do repositório, com o link no `README.md` da raiz.

📄 **Modelo:** [`roadmap.md`](templates/roadmap.md)

### 6. Fundação do repositório

**Entregável principal: o repositório pronto para desenvolver**, com o `README.md` da raiz explicando como instalar e rodar o projeto.

- [ ] Repositório remoto criado, com a branch `main` protegida. Este item é feito na [fase 0](#0-repositório-marcos-e-issues)
- [ ] Estrutura de pastas criada conforme o ADR de organização do repositório
- [ ] Projetos iniciais do backend, do app e do código compartilhado gerados com a stack decidida
- [ ] Verificação de tipos no modo mais estrito em todos os pacotes, se a linguagem tiver
- [ ] Lint e formatação automática de código, com as ferramentas em ADR
- [ ] Hooks de commit que rodam lint e formatação, e validação das mensagens no padrão Conventional Commits, com as ferramentas em ADR
- [ ] Banco de dados local para desenvolvimento, configurado em `infra/`, com a ferramenta em ADR
- [ ] Um `.env.example` por app. Segredos nunca vão para o Git
- [ ] Ambientes definidos: dev, staging e prod

📁 **Arquivos:**

- README do projeto (como instalar e rodar), que completa o README mínimo da fase 0: `README.md`
- Configurações de tipos, lint, formatação e hooks de commit: raiz do repositório
- Configuração do banco local: `infra/`
- Exemplo de variáveis de ambiente, um por app: `apps/api/.env.example` e `apps/mobile/.env.example`

📄 **Modelo:** [`readme.md`](templates/readme.md)

### 7. Backend (`apps/api`)

**Entregável principal: a API funcionando e documentada**: código em `apps/api`, contrato OpenAPI publicado e `apps/api/README.md`.

- [ ] Um módulo por contexto de domínio
- [ ] Camadas: controller → caso de uso → domínio → repositório. As regras de domínio não dependem do framework
- [ ] Acesso ao banco conforme o ADR, com migrações versionadas
- [ ] Validação de toda entrada, com a abordagem em ADR
- [ ] Erros padronizados com tratamento centralizado, no formato Problem Details (RFC 9457)
- [ ] Autenticação e autorização: cada usuário acessa somente os próprios dados
- [ ] Logs estruturados, limite de requisições (rate limiting), cabeçalhos de segurança HTTP e CORS, com as bibliotecas em ADR
- [ ] Documentação OpenAPI publicada, conforme o ADR do contrato da API
- [ ] Endpoint de health check

📁 **Arquivos:**

- Código da API: `apps/api/`
- Migrações do banco: em `apps/api/`, na pasta que a ferramenta de acesso ao banco usar
- README da API (variáveis de ambiente e scripts): `apps/api/README.md`
- Contrato da API, escrito à mão ou gerado, conforme o ADR: `docs/api/openapi.yaml`

📄 **Modelos:** README [`readme.md`](templates/readme.md) e contrato da API [`openapi.yaml`](templates/openapi.yaml)

> **Regras de ouro:** datas e horários trafegam em ISO 8601, com fuso, e ficam em UTC no banco; o fuso do usuário só entra na exibição. Se o domínio tiver valores monetários, eles são sempre **inteiros em centavos** no código e `BIGINT` ou `NUMERIC` no banco. Nunca `float`.

### 8. Mobile (`apps/mobile`)

**Entregável principal: o app funcionando**, com o `apps/mobile/README.md` explicando como rodar e gerar builds.

- [ ] Organização por feature (`src/features/<feature>/`)
- [ ] Navegação entre telas
- [ ] Gerenciamento do estado vindo da API e do estado local do app, em ADR
- [ ] Formulários com validação, reaproveitando as regras de `packages/domain` quando houver o pacote compartilhado, com as bibliotecas em ADR
- [ ] Cliente HTTP tipado, gerado a partir do OpenAPI
- [ ] Armazenamento seguro de tokens no dispositivo e armazenamento local para dados offline, com as bibliotecas em ADR
- [ ] Recursos do aparelho exigidos pelos requisitos (ex.: notificações, câmera, biometria)
- [ ] Estados de carregamento, erro e vazio em todas as telas
- [ ] Internacionalização e acessibilidade

📁 **Arquivos:**

- Código do app, organizado por feature: `apps/mobile/src/features/<feature>/`
- README do app (como rodar no emulador e gerar builds): `apps/mobile/README.md`

📄 **Modelo:** [`readme.md`](templates/readme.md)

### 9. Qualidade e testes

**Entregável principal: a Estratégia de Testes**, que define o que testar, em qual nível, com quais critérios e com quais ferramentas, cada uma registrada em ADR. O [modelo de Pull Request](templates/pull-request.md) leva a Definition of Done para todo PR.

- [ ] Critérios de aceite das histórias transformados em casos de teste, com o identificador da história (ver [rastreabilidade](#rastreabilidade))
- [ ] Testes unitários das regras de domínio, com TDD nas regras críticas (ex.: prazos, recorrências, permissões)
- [ ] Testes de integração da API com banco real e testes de ponta a ponta da API
- [ ] Testes de componentes no app
- [ ] Testes de ponta a ponta no app, nos fluxos críticos (ex.: login e o fluxo principal do produto)
- [ ] Toda mudança entra por Pull Request, revisado por outra pessoa (em projeto individual, autorrevisão)
- [ ] Análise automática de dependências vulneráveis e análise estática de segurança, com as ferramentas em ADR

📁 **Arquivos:**

- Estratégia de Testes: `docs/architecture/estrategia-de-testes.md`
- Testes unitários e de componentes: onde a convenção da linguagem escolhida mandar
- Testes de integração e de ponta a ponta da API: `apps/api/test/`
- Testes de ponta a ponta do app: em `apps/mobile/`, na pasta que a ferramenta escolhida usar
- Modelo de PR: `.github/pull_request_template.md` do projeto ou, para valer em todos os repositórios da conta ou organização, no mesmo caminho dentro de um repositório público chamado `.github`

📄 **Modelos:**

- Estratégia de Testes: [`estrategia-de-testes.md`](templates/estrategia-de-testes.md)
- Pull Request: [`pull-request.md`](templates/pull-request.md)

### 10. CI/CD

**Entregável principal: o pipeline de CI/CD funcionando**, com um `CHANGELOG.md` por app registrando o que muda em cada versão.

- [ ] Pipeline de CI em `.github/workflows/`: instalação → análise estática → testes → build, rodando só nos pacotes afetados pela mudança
- [ ] Deploy automático da API em staging a cada merge na `main`
- [ ] Build dos binários e envio às lojas, com o serviço em ADR. Atualizações OTA do app, se a stack permitir
- [ ] Versionamento semântico e changelog, com a ferramenta em ADR

📁 **Arquivos:**

- Workflows de CI/CD: `.github/workflows/`
- Configuração de build e envio do app: `apps/mobile/`
- Changelog, um por app, gerado pela ferramenta de versionamento: `apps/api/CHANGELOG.md` e `apps/mobile/CHANGELOG.md`

📄 **Modelo:** [`changelog.md`](templates/changelog.md)

### 11. Infraestrutura e deploy

**Entregável principal: o ambiente de produção no ar**, com a visão de implantação preenchida na seção 7 do Documento de Arquitetura e um runbook para cada procedimento manual (deploy, restauração de backup).

- [ ] Hospedagem da API, em ADR
- [ ] Banco gerenciado, com backups automáticos e um teste de restauração
- [ ] Segredos guardados no provedor e no CI
- [ ] HTTPS e domínio
- [ ] (Opcional) Infraestrutura como código, com a ferramenta em ADR

📁 **Arquivos:**

- Visão de implantação: seção 7 de `docs/architecture/arquitetura.md`
- Runbooks dos procedimentos manuais (deploy, restauração de backup), um por procedimento: `docs/operations/runbooks/titulo-curto.md`
- Infraestrutura como código (opcional): `infra/`

📄 **Modelos:** runbook [`runbook.md`](templates/runbook.md) e Documento de Arquitetura [`documento-de-arquitetura.md`](templates/documento-de-arquitetura.md) (seção 7)

### 12. Release

**Entregáveis principais: a Política de Privacidade, os Termos de Uso e o checklist de release** de cada versão publicada nas lojas, que também registra a homologação.

- [ ] Beta pelo TestFlight (iOS) e pelo teste interno do Google Play
- [ ] Homologação: o cliente ou responsável pelo produto confere a versão beta contra os critérios de aceite e aprova antes da publicação
- [ ] Política de privacidade, a partir do mapa de dados pessoais da fase 4, e termos de uso (LGPD)
- [ ] Formulários de privacidade das lojas (App Privacy e Data safety)
- [ ] Página nas lojas: ícone, screenshots e descrição
- [ ] Rollout gradual

📁 **Arquivos:**

- Política de Privacidade: `docs/release/politica-de-privacidade.md`
- Termos de Uso: `docs/release/termos-de-uso.md`
- Checklist de release com os textos das lojas, um por versão: `docs/release/release-X.Y.Z.md`

A política e os termos também precisam estar publicados em uma URL pública.

📄 **Modelos:**

- Política de Privacidade: [`politica-de-privacidade.md`](templates/politica-de-privacidade.md)
- Termos de Uso: [`termos-de-uso.md`](templates/termos-de-uso.md)
- Checklist de release: [`checklist-de-release.md`](templates/checklist-de-release.md)

### 13. Observabilidade e operação

**Entregável principal: o documento de SLOs**, com indicadores, metas e orçamento de erro, e um runbook para cada alerta.

- [ ] Monitoramento de erros e crashes no app e na API, com o serviço em ADR
- [ ] Logs centralizados, métricas e traces, seguindo o padrão OpenTelemetry
- [ ] Alertas e SLOs simples (ex.: 99% das requisições abaixo de 500 ms)
- [ ] Analytics de produto, sem enviar dados pessoais ou sensíveis, com a ferramenta em ADR

📁 **Arquivos:**

- SLOs: `docs/operations/slo.md`
- Runbooks de resposta a alertas, um por alerta: `docs/operations/runbooks/titulo-curto.md`

📄 **Modelos:** SLOs [`slo.md`](templates/slo.md) e runbook [`runbook.md`](templates/runbook.md)

### 14. Manutenção e evolução

**Entregáveis principais: post-mortems, retrospectivas e issues**: um post-mortem para cada incidente, uma retrospectiva a cada marco, e bugs e dívida técnica registrados como issues.

- [ ] Triagem de bugs e de feedback
- [ ] Dívida técnica registrada no backlog
- [ ] Dependências atualizadas, incluindo os upgrades de versão dos frameworks do app e do backend
- [ ] Retrospectiva a cada marco e post-mortem para cada incidente

📁 **Arquivos:**

- Post-mortems, um por incidente: `docs/operations/postmortems/AAAA-MM-DD-titulo-curto.md`
- Retrospectivas, uma por marco: `docs/retrospectives/AAAA-MM-DD-nome-do-marco.md`
- Modelo de relato de bug: `.github/ISSUE_TEMPLATE/bug-report.md` do projeto ou do repositório `.github` da conta, como o modelo de PR (fase 9)

Bugs e dívida técnica ficam como issues no repositório remoto, não como arquivos.

📄 **Modelos:**

- Post-mortem: [`postmortem.md`](templates/postmortem.md)
- Retrospectiva: [`retrospectiva.md`](templates/retrospectiva.md)
- Relato de bug: [`bug-report.md`](templates/bug-report.md)

---

## Índice de documentos

| Documento | Fase | Modelo | Baseado em | Destino |
| --- | --- | --- | --- | --- |
| Briefing | 1 | [`briefing.md`](templates/briefing.md) | Termo de abertura do projeto (PMBOK) | `docs/product/briefing.md` |
| Documento de Visão | 1 | [`documento-de-visao.md`](templates/documento-de-visao.md) | RUP (Visão) e Wiegers (Vision and Scope) | `docs/product/visao.md` |
| Índice da Especificação de Requisitos | 2 | [`indice-de-requisitos.md`](templates/indice-de-requisitos.md) | Product Backlog (Scrum) e MoSCoW | `docs/requirements/README.md` |
| User story | 2 | [`user-story.md`](templates/user-story.md) | Connextra e Gherkin | `docs/requirements/historias/US-NNN-titulo-curto.md` |
| Regras de negócio | 2 | [`regras-de-negocio.md`](templates/regras-de-negocio.md) | Catálogo de regras de Wiegers e Beatty | `docs/requirements/regras-de-negocio.md` |
| Requisitos não funcionais | 2 | [`requisitos-nao-funcionais.md`](templates/requisitos-nao-funcionais.md) | ISO/IEC 25010:2023 e Volere | `docs/requirements/requisitos-nao-funcionais.md` |
| Glossário | 2 | [`glossario.md`](templates/glossario.md) | Linguagem ubíqua (DDD) e arc42 | `docs/glossary.md` |
| Especificação de UX/UI | 3 | [`especificacao-de-ux.md`](templates/especificacao-de-ux.md) | WCAG 2.2 AA, Apple HIG e Material Design | `docs/design/especificacao-de-ux.md` |
| Documento de Arquitetura | 4 | [`documento-de-arquitetura.md`](templates/documento-de-arquitetura.md) | arc42 e C4 model | `docs/architecture/arquitetura.md` |
| Modelo de Ameaças | 4 | [`modelo-de-ameacas.md`](templates/modelo-de-ameacas.md) | Quatro perguntas de Shostack e STRIDE | `docs/architecture/modelo-de-ameacas.md` |
| ADR | 4 em diante | [`adr.md`](templates/adr.md) | Nygard e MADR | `docs/adr/NNNN-titulo-curto.md` |
| Radar Tecnológico | 4 em diante | [`radar-tecnologico.md`](templates/radar-tecnologico.md) | Technology Radar (Thoughtworks) | `docs/architecture/radar-tecnologico.md` |
| Contrato da API | 4 e 7 | [`openapi.yaml`](templates/openapi.yaml) | OpenAPI 3.2 e RFC 9457 | `docs/api/openapi.yaml` |
| Roadmap | 5 | [`roadmap.md`](templates/roadmap.md) | Now-Next-Later | `docs/product/roadmap.md` |
| README | 6 a 8 | [`readme.md`](templates/readme.md) | Standard Readme | `README.md`, `apps/api/README.md`, `apps/mobile/README.md` |
| Estratégia de Testes | 9 | [`estrategia-de-testes.md`](templates/estrategia-de-testes.md) | ISO/IEC/IEEE 29119-3 e pirâmide de testes | `docs/architecture/estrategia-de-testes.md` |
| Modelo de Pull Request | 9 | [`pull-request.md`](templates/pull-request.md) | Modelos de PR do GitHub | `.github/pull_request_template.md`, no projeto ou no repositório `.github` da conta |
| Changelog | 10 | [`changelog.md`](templates/changelog.md) | Keep a Changelog e SemVer | `apps/api/CHANGELOG.md`, `apps/mobile/CHANGELOG.md` |
| Runbook | 11 e 13 | [`runbook.md`](templates/runbook.md) | Estrutura usual de runbooks em SRE | `docs/operations/runbooks/titulo-curto.md` |
| Política de Privacidade | 4 e 12 | [`politica-de-privacidade.md`](templates/politica-de-privacidade.md) | LGPD, arts. 9 e 18 | `docs/release/politica-de-privacidade.md` |
| Termos de Uso | 12 | [`termos-de-uso.md`](templates/termos-de-uso.md) | Estrutura comum de apps (sem padrão validado) | `docs/release/termos-de-uso.md` |
| Checklist de release | 12 | [`checklist-de-release.md`](templates/checklist-de-release.md) | Requisitos da App Store Connect e do Play Console | `docs/release/release-X.Y.Z.md` |
| SLOs | 13 | [`slo.md`](templates/slo.md) | Google SRE Workbook | `docs/operations/slo.md` |
| Post-mortem | 14 | [`postmortem.md`](templates/postmortem.md) | Google SRE Book | `docs/operations/postmortems/AAAA-MM-DD-titulo-curto.md` |
| Retrospectiva | 14 | [`retrospectiva.md`](templates/retrospectiva.md) | Derby e Larsen (Agile Retrospectives) | `docs/retrospectives/AAAA-MM-DD-nome-do-marco.md` |
| Relato de bug | 14 | [`bug-report.md`](templates/bug-report.md) | Modelos de issue do GitHub | `.github/ISSUE_TEMPLATE/bug-report.md`, no projeto ou no repositório `.github` da conta |

## Referências

- C4 model: https://c4model.com
- ADRs: https://adr.github.io
- Conventional Commits: https://www.conventionalcommits.org/pt-br
- OWASP MASVS: https://mas.owasp.org
- OWASP API Security Top 10: https://owasp.org/API-Security
- arc42: https://arc42.org
- MADR: https://adr.github.io/madr/
- ISO/IEC 25010:2023: https://www.iso.org/standard/78176.html
- Threat Modeling Manifesto: https://www.threatmodelingmanifesto.org
- WCAG 2.2: https://www.w3.org/TR/WCAG22/
- OpenAPI Specification: https://spec.openapis.org/oas/latest.html
- Technology Radar (Thoughtworks): https://www.thoughtworks.com/radar
- Standard Readme: https://github.com/RichardLitt/standard-readme
- Keep a Changelog: https://keepachangelog.com/pt-BR/1.1.0/
- Google SRE (livros e Workbook): https://sre.google/books/
- LGPD (Lei 13.709/2018): https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm
