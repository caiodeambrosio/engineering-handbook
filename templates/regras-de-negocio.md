# Regras de negócio

<!--
Modelo. Copie para docs/requirements/regras-de-negocio.md.
Baseado em: catálogo de regras de negócio de Karl Wiegers e Joy Beatty (livro "Software Requirements"),
com as colunas ID, definição, tipo, estática ou dinâmica e origem.

Uma regra de negócio é uma política, lei ou cálculo do domínio que existe independentemente do software.
As histórias citam as regras que aplicam pelo ID (RN-NN). Não reaproveite IDs de regras removidas.
As linhas da tabela são exemplos: substitua pelas regras do seu produto.
-->

- Versão: 0.1
- Data: AAAA-MM-DD

## Catálogo

| ID | Regra | Tipo | Estática ou dinâmica | Origem |
| --- | --- | --- | --- | --- |
| RN-01 | Uma tarefa não concluída cujo prazo já passou está atrasada. | Inferência | Estática | Domínio |
| RN-02 | Uma lista pode ter no máximo 500 tarefas abertas. | Restrição | Dinâmica | Decisão de produto |
| RN-03 | <!-- descreva a regra --> | <!-- tipo --> | <!-- estática ou dinâmica --> | <!-- origem --> |

## Tipos de regra

- **Fato:** algo verdadeiro sobre o domínio. Ex.: toda tarefa pertence a exatamente uma lista.
- **Restrição:** algo que o sistema deve impedir ou exigir. Ex.: o título de uma tarefa não pode ficar vazio.
- **Ativador de ação:** uma condição que dispara uma ação. Ex.: se uma tarefa vencer nas próximas 24 horas, avisar o usuário.
- **Inferência:** um fato novo que se conclui de outros. Ex.: uma tarefa não concluída com prazo vencido está atrasada (RN-01).
- **Cálculo:** uma fórmula. Ex.: o progresso de uma lista é o número de tarefas concluídas dividido pelo total de tarefas.

## Estática ou dinâmica

- **Estática:** dificilmente muda (leis, definições do domínio).
- **Dinâmica:** pode mudar com o tempo ou por decisão de produto (limites, prazos, percentuais). Regras dinâmicas pedem atenção extra: evite fixá-las no código sem configuração.

## Histórico de versões

| Data | Versão | Descrição |
| --- | --- | --- |
| AAAA-MM-DD | 0.1 | Criação do documento |
