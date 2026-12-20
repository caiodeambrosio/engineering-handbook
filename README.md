# Engineering Handbook

Um processo de desenvolvimento de software de ponta a ponta, da descoberta do problema à operação em produção, com modelos de documentos baseados em padrões de mercado.

**[Ler o guia →](guia-de-desenvolvimento.md)**

## Sobre

O guia diz o que produzir em cada fase de um projeto, onde guardar cada artefato e o que uma entrega precisa cumprir para ser considerada pronta. Ele foi escrito para projetos com backend (API) e app mobile, mas a maior parte das práticas vale para qualquer produto digital.

| Conteúdo | O que tem |
| --- | --- |
| [`guia-de-desenvolvimento.md`](guia-de-desenvolvimento.md) | As fases 0 a 14 do processo, com entregáveis e checklists; as convenções (estrutura do repositório, branches, commits, rastreabilidade, Definition of Done); e o índice de documentos |
| [`templates/`](templates/) | 26 modelos de documentos, um para cada entregável do guia |

## Princípios

- **Processo, não decisões.** O guia diz o que decidir e onde registrar. Cada escolha de tecnologia vira um ADR no projeto. Por isso o guia não cita ferramentas nem bibliotecas, só padrões de mercado, e continua valendo quando a stack muda.
- **Fatias verticais.** Depois das fases de preparação, o trabalho segue em ciclos curtos, e cada um entrega uma funcionalidade de ponta a ponta: API, app, testes, documentação e deploy.
- **Docs-as-code.** A documentação vive no repositório e muda no mesmo PR que o código.
- **Segurança desde o início.** A modelagem de ameaças acontece na arquitetura, não só antes do release.
- **Rastreabilidade.** Histórias, regras de negócio e requisitos não funcionais têm identificadores permanentes que ligam a especificação ao código, aos testes e aos PRs.

## Fases

| Fase | Entregável principal |
| --- | --- |
| 0. Repositório, marcos e issues | Repositório remoto com os marcos e uma issue por fase, antes de qualquer documento |
| 1. Descoberta e concepção | Documento de Visão, a partir do briefing |
| 2. Levantamento de requisitos | Especificação de Requisitos: user stories, regras de negócio, requisitos não funcionais e glossário |
| 3. Design de UX/UI | Especificação de UX/UI e protótipo navegável, validado pelo cliente |
| 4. Arquitetura | Documento de Arquitetura, Modelo de Ameaças, ADRs, Radar Tecnológico e contrato OpenAPI |
| 5. Planejamento | Roadmap Now-Next-Later, com estimativa por marco |
| 6. Fundação do repositório | Repositório pronto para desenvolver |
| 7. Backend | API funcionando e documentada |
| 8. Mobile | App funcionando |
| 9. Qualidade e testes | Estratégia de Testes |
| 10. CI/CD | Pipeline de CI/CD e changelog |
| 11. Infraestrutura e deploy | Ambiente de produção e runbooks |
| 12. Release | Política de Privacidade, Termos de Uso e checklist de release, com a homologação |
| 13. Observabilidade e operação | SLOs e runbooks de alerta |
| 14. Manutenção e evolução | Post-mortems, retrospectivas e issues |

## Referências

Cada modelo diz, no comentário do topo, em qual referência se baseia. Entre elas:

- **Requisitos:** ISO/IEC/IEEE 29148, user stories no formato Connextra com critérios em Gherkin, ISO/IEC 25010:2023 e Volere
- **Arquitetura:** arc42, C4 model, ADRs (Nygard e MADR) e Technology Radar
- **Segurança:** STRIDE, OWASP API Security Top 10 e OWASP MASVS
- **UX:** WCAG 2.2 AA, Apple Human Interface Guidelines e Material Design
- **Testes:** ISO/IEC/IEEE 29119-3 e pirâmide de testes
- **API:** OpenAPI 3.2 e Problem Details (RFC 9457)
- **Entrega e operação:** Conventional Commits, Keep a Changelog, SemVer e Google SRE (SLOs, post-mortems)
- **Privacidade:** LGPD

## Como usar em um projeto

O projeto não copia o guia nem os modelos: ele aponta para este repositório e guarda só os próprios documentos.

1. Comece pela [fase 0](guia-de-desenvolvimento.md#0-repositório-marcos-e-issues) do guia, antes de qualquer documento: crie o repositório remoto, os marcos e uma issue por fase, e faça o primeiro commit com um README mínimo. O README traz o link para o guia, fixado no commit que o projeto vai seguir, o mesmo dos links das issues. O [modelo de README](templates/readme.md), usado na fase 6, mantém esse link na seção Documentação.
2. Siga as fases 1 a 6 para preparar o projeto e marque o andamento nas issues de fase. Depois, trabalhe em ciclos de fatia vertical.
3. Para cada entregável, abra o modelo em [`templates/`](templates/), copie o conteúdo para o destino indicado na fase e preencha. As instruções dos modelos ficam em comentários, que o GitHub esconde na visualização normal: abra o modelo na visão **Code** ou **Raw** para vê-las.
4. Registre cada decisão de tecnologia em um ADR do projeto e as alternativas no Radar Tecnológico. Se o projeto usar outra estrutura de pastas, registre em ADR a correspondência com a [estrutura de referência](guia-de-desenvolvimento.md#estrutura-do-repositório).
5. Para não copiar os modelos de PR e de relato de bug em cada projeto, coloque-os em um repositório público chamado `.github` na sua conta ou organização, em `.github/pull_request_template.md` e `.github/ISSUE_TEMPLATE/bug-report.md`. O GitHub usa esses arquivos em todos os repositórios da conta que não tiverem os próprios.

Os exemplos dos modelos usam um app fictício de lista de tarefas. Troque pelos exemplos do seu domínio.

## Licença

[CC BY 4.0](LICENSE): você pode copiar e adaptar este material, inclusive para uso comercial, desde que dê o crédito ao autor.
