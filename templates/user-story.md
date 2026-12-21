# US-NNN. Título da história

<!--
Modelo. Copie para docs/requirements/historias/US-NNN-titulo-curto.md,
usando o próximo número livre. Não reaproveite números de histórias descartadas.
Depois de criar, adicione a história ao índice em docs/requirements/README.md.
Baseado em: formato de user story da Connextra ("Como..., quero..., para...")
e critérios de aceite em Gherkin (Cucumber), no estilo Dado / Quando / Então.
-->

- Épico: <!-- ex.: Tarefas -->
- Prioridade: <!-- Must | Should | Could | Won't -->
- Regras de negócio: <!-- ex.: RN-01, RN-03 -->
- Requisitos não funcionais: <!-- ex.: RNF-02 -->

## História

Como [tipo de usuário], quero [ação] para [benefício].

## Critérios de aceite

<!--
Um cenário por comportamento esperado, incluindo os casos de erro.
O bloco começa pelo nome da funcionalidade, sem repetir a frase da seção
História: ela fica num lugar só, e uma mudança na história não precisa
ser feita duas vezes.
O cenário abaixo é um exemplo: substitua pelos cenários da sua história.
-->

```gherkin
Funcionalidade: Concluir tarefa

  Cenário: Tarefa aberta
    Dado que estou autenticado e a lista "Casa" tem 3 tarefas abertas
    Quando marco a tarefa "Trocar a lâmpada da sala" como concluída
    Então a lista "Casa" passa a ter 2 tarefas abertas
```

## Observações

<!-- Dúvidas em aberto, casos de borda, links para protótipos. -->
