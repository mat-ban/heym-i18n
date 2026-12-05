# Switch

O nó **Switch** encaminha a execução para diferentes caminhos com base na correspondência de um valor com casos definidos. Suporta N casos, além de um caso padrão.

## Visão geral

| Propriedade | Valor |
|----------|-------|
| Entradas | 1 |
| Saídas | n (uma por caso + padrão) |
| Saída | `$nodeLabel.branch` (`case-0`, `case-1`, … ou `default`) e `$nodeLabel.value`. A entrada não é repassada: leia os campos de um nó anterior pelo respetivo label |

## Parâmetros

| Parâmetro | Tipo | Descrição |
|-----------|------|-------------|
| `label` | string | Identificador do nó (camelCase) |
| `expression` | expression | Valor a ser avaliado (ex.: `$input.category`) |
| `cases` | string[] | Valores de caso a serem correspondidos (ex.: `["case1", "case2", "case3"]`) |

## Handles de aresta

- Cada caso recebe um handle de origem com o nome do respetivo índice: `case-0`, `case-1`, `case-2`, …
- `default` para valores sem correspondência

## Exemplo

```json
{
  "type": "switch",
  "data": {
    "label": "routeByCategory",
    "expression": "$classifier.category",
    "cases": ["sales", "support", "billing"]
  }
}
```

Conecte as arestas com `sourceHandle` definido como `case-0`, `case-1`, `case-2`, … para os casos pela ordem, ou `default` para valores sem correspondência.

## Relacionados

- [Tipos de nó](../reference/node-types.md) – Visão geral de todos os tipos de nó
- [Nó Condition](./condition-node.md) – Ramificação if/else
- [DSL de expressão](../reference/expression-dsl.md) – Sintaxe de expressão
