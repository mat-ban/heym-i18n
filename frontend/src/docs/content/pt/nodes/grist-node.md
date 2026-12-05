# Grist

O nó **Grist** lê, grava e gerencia dados em planilhas do Grist. Utilize-o para operações CRUD, atualizações em lote e automação de planilhas.

## Visão geral

| Propriedade | Valor |
|----------|-------|
| Entradas | 1 |
| Saídas | 1 |
| Saída | `$nodeLabel.records`, `$nodeLabel.record`, `$nodeLabel.success`, `$nodeLabel.id` |

## Parâmetros

| Parâmetro | Tipo | Descrição |
|-----------|------|-------------|
| `credentialId` | UUID | Credencial do Grist em [Credenciais](../tabs/credentials-tab.md) |
| `gristOperation` | string | Operação: `getRecord`, `getRecords`, `createRecord`, `createRecords`, `updateRecord`, `updateRecords`, `deleteRecord`, `listTables`, `listColumns` |
| `gristDocId` | expression | ID do documento (a partir da URL do Grist) |
| `gristTableId` | expression | ID da tabela |
| `gristRecordId` | expression | ID do registro (operações de registro único) |
| `gristRecordData` | JSON string | Valores dos campos para criação/atualização. Utilize **IDs de coluna** (ex.: `User_Name`), não rótulos. |
| `gristRecordsData` | JSON string | Array de registros para operações em lote. Para `updateRecords`, cada registro é `{"id": 1, "fields": {"Status": "Done"}}` ou a forma plana `{"id": 1, "Status": "Done"}`, em que cada chave exceto `id` é uma coluna |
| `gristFilter` | JSON string | Filtro: `{"Column_ID": [values]}` |
| `gristSort` | string | Ordenação: `Column_ID` ou `-Column_ID` (decrescente) |
| `gristLimit` | number | Número máximo de registros. Um nó adicionado a partir do canvas começa em `100`; vazio retorna todos os registros |

## IDs de coluna vs rótulos

Utilize **IDs de coluna** (com underscores, ex.: `User_Name`) em `gristRecordData` e nos filtros, e não os rótulos exibidos. Use `listColumns` para descobrir os IDs de coluna.

## Exemplo – Obter registros

```json
{
  "type": "grist",
  "data": {
    "label": "getUsers",
    "credentialId": "grist-credential-uuid",
    "gristOperation": "getRecords",
    "gristDocId": "doc-id",
    "gristTableId": "Users",
    "gristFilter": "{\"User_Status\": [\"Active\"]}",
    "gristLimit": 50
  }
}
```

## Exemplo – Criar registro

```json
{
  "type": "grist",
  "data": {
    "label": "createUser",
    "credentialId": "grist-credential-uuid",
    "gristOperation": "createRecord",
    "gristDocId": "doc-id",
    "gristTableId": "Users",
    "gristRecordData": "{\"User_Name\": \"$userInput.body.name\", \"Email_Address\": \"$userInput.body.email\"}"
  }
}
```

## Relacionados

- [Tipos de nó](../reference/node-types.md) – Visão geral de todos os tipos de nó
- [Aba Credenciais](../tabs/credentials-tab.md) – Adicionar chave de API do Grist
- [Integrações de terceiros](../reference/integrations.md#grist) – Configuração da credencial do Grist
