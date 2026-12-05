# Switch

**Switch** node насочва изпълнението по различни пътища въз основа на съвпадение на стойност с дадени случаи (cases). Поддържа N на брой случаи плюс случай по подразбиране (default).

## Общ преглед

| Свойство | Стойност |
|----------|-------|
| Входове | 1 |
| Изходи | n (по един за всеки случай + default) |
| Изход | `$nodeLabel.branch` (`case-0`, `case-1`, … или `default`) и `$nodeLabel.value`. Входът не се предава нататък: четете полетата на предишен възел по неговия етикет |

## Параметри

| Параметър | Тип | Описание |
|-----------|------|-------------|
| `label` | string | Идентификатор на node (camelCase) |
| `expression` | expression | Стойност за оценяване (напр. `$input.category`) |
| `cases` | string[] | Стойности на случаите за съвпадение (напр. `["case1", "case2", "case3"]`) |

## Edge Handles

- Всеки случай получава source handle, именуван по своя индекс: `case-0`, `case-1`, `case-2`, …
- `default` за стойности без съвпадение

## Пример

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

Свържете edges с `sourceHandle`, зададен на `case-0`, `case-1`, `case-2`, … за случаите по ред или `default` за стойности без съвпадение.

## Свързани

- [Node Types](../reference/node-types.md) – Общ преглед на всички типове nodes
- [Condition Node](./condition-node.md) – If/else разклоняване
- [Expression DSL](../reference/expression-dsl.md) – Синтаксис на изрази
