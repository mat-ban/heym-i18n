# エラーハンドラー

**Error Handler** ノードは、Workflow 内の任意のノードから発生したエラーをキャッチします。配置されている場合、いずれかのノードが失敗すると自動的に実行されます。受信接続は不要で、Workflow エンジンによってトリガーされます。

## 概要

| プロパティ | 値 |
|----------|-------|
| 入力 | 0（エラー時にトリガー） |
| 出力 | 1 |
| 出力内容 | `$nodeLabel.error.message`、`$nodeLabel.error.node_label`、`$nodeLabel.error.node_type`、`$nodeLabel.error.node_id`、および `message` が設定されている場合の `$nodeLabel.message` |

## パラメータ

| パラメータ | 型 | 説明 |
|-----------|------|-------------|
| `label` | string | ノード識別子（camelCase） |
| `message` | expression | 任意。デフォルト（キャンバス上で事前入力済み）: `$error.message`。そのテキストは `message` として出力に追加されます。その中で、`$error.message`、`$error.node_label`、`$error.node_type`、`$error.node_id` が失敗の内容を表します |

## エラーコンテキスト

Error Handler の実行時には、以下のフィールドが利用可能です：

| フィールド | 説明 |
|-------|-------------|
| `$errorHandler.error.message` | エラーメッセージ文字列 |
| `$errorHandler.error.node_label` | 失敗したノードのラベル |
| `$errorHandler.error.node_type` | 失敗したノードのタイプ |
| `$errorHandler.error.node_id` | 失敗したノードの ID |

## ユースケース

- 失敗時に [Telegram](./telegram-node.md)、[Slack](./slack-node.md)、または [Send Email](./send-email-node.md) の通知を送信する
- 外部システムへエラーをログ記録する
- [Output](./output-node.md) を介してカスタムエラーレスポンスを返す

Error Handler は Workflow ごとに 1 つだけ配置できます。

## 例

```json
{
  "type": "errorHandler",
  "data": {
    "label": "catchErrors"
  }
}
```

カスタムエラーレスポンスのために Output へ接続します：
```json
{"message": "Error: $errorHandler.error.message at $errorHandler.error.node_label"}
```

または通知のために Slack へ接続します：
```json
{"message": "Workflow failed: $errorHandler.error.message in $errorHandler.error.node_label"}
```

## 関連項目

- [Node Types](../reference/node-types.md) – すべてのノードタイプの概要
- [Telegram Node](./telegram-node.md) – エラー時の通知
- [Slack Node](./slack-node.md) – エラー時の通知
- [Send Email Node](./send-email-node.md) – メールアラート
- [Throw Error Node](./throw-error-node.md) – 意図的なエラー
