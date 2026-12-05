# コンバーター

**Converter** ノードは、コードを書くことなくデータとファイルをフォーマット間で変換します。技術に依存しない設計のため、対応フォーマットは今後も追加できます。CSV、JSON、XML データの双方向変換、Tesseract OCR による画像や PDF からのテキスト抽出、保存済みファイルの別フォーマットへの書き換えを行います。音声ファイル内のスピーチをテキストに文字起こしすることもできます。

## 概要

| プロパティ | 値 |
|----------|-------|
| 入力 | 1 |
| 出力 | 1 |
| 出力内容 | `$nodeLabel.result`（`csvToJson` / `xmlToJson` ではパース済みデータ、`jsonToCsv` / `jsonToXml` ではテキスト、`imageToText` / `pdfToText` では抽出テキスト、`fileConvert` では新しいファイルのメタデータ、`audioToText` の場合は文字起こし） |

## パラメータ

| パラメータ | 型 | 説明 |
|-----------|------|-------------|
| `label` | string | ノード識別子（camelCase） |
| `conversion` | string | `csvToJson`（CSV テキスト → 行オブジェクトの配列）、`jsonToCsv`（オブジェクト/行の配列 → CSV テキスト）、`xmlToJson`（XML テキスト → オブジェクト）、`jsonToXml`（オブジェクト → XML テキスト）、`imageToText`（画像を OCR）、`pdfToText`（選択した PDF の各ページを OCR）、`audioToText`（音声ファイル内のスピーチをテキストに文字起こし）、`fileConvert`（保存済みファイルを別フォーマットに書き換え）のいずれか |
| `source` | expression | 変換対象のデータ。空欄の場合はノードの最初の入力を使用します |
| `delimiter` | string | 単一文字のフィールド区切り文字（デフォルト `,`） |
| `hasHeader` | boolean | `csvToJson` のみ — 先頭行をヘッダーとして扱います（デフォルト `true`） |
| `trimValues` | boolean | `csvToJson` のみ — ヘッダー名とセル値の前後の空白を除去します（デフォルト `true`） |
| `includeHeader` | boolean | `jsonToCsv` のみ — ヘッダー行を出力します（デフォルト `true`） |
| `converterColumns` | string | `jsonToCsv` のみ — 任意のカンマ区切り列順 |
| `converterFileId` | expression | ファイル変換 — 読み込む Heym Drive ファイル。例：`$Upload.file.id` |
| `converterTargetFormat` | string | `fileConvert` のみ — 出力フォーマット（`pdf`、`docx`、`html`、`md`、`txt`、`csv`、`epub`、`jpg`、`png`、`bmp`、`webp`） |
| `ocrLanguage` | string | OCR のみ — `auto`（デフォルト）、`tur` などの Tesseract コード、または `custom` |
| `ocrLanguageCustom` | string | OCR のみ — `ocrLanguage` が `custom` の場合に使用する言語コード。例：`eng+tur` |
| `ocrEncoding` | string | OCR のみ — テキストを正規化する文字セット（デフォルト `utf-8`） |
| `ocrNormalizeUnicode` | boolean | OCR のみ — NFC 正規化を適用します（デフォルト `true`） |
| `ocrPsm` | string | OCR のみ — Tesseract のページセグメンテーションモード（デフォルト `3`） |
| `ocrDpi` | number | `pdfToText` のみ — ページのラスタライズ DPI（デフォルト `300`） |
| `ocrPageRange` | expression | `pdfToText` のみ — `3` または `2-5`。空欄の場合は全ページ |
| `sttLanguage` | string | `audioToText` のみ — `auto`（デフォルト）、`tr` などの言語コード、または `custom` |
| `sttLanguageCustom` | string | `audioToText` のみ — `sttLanguage` が `custom` の場合に使用する言語コード。例：`yue` |

## 動作

- **`csvToJson`** はソースの CSV テキストをパースします。`hasHeader: true` の場合、各行はヘッダー値でキー付けされたオブジェクトになります。`hasHeader: false` の場合、各行はセル値の配列になります。引用符で囲まれたフィールド、埋め込まれた区切り文字、埋め込まれた改行は RFC 4180 に従って処理されます。先頭の UTF-8 BOM（Excel エクスポートで一般的）は除去され、重複するヘッダー名は実際の列を上書きすることなく一意化されます（`a, a, a_2` → `a`、`a_3`、`a_2`）。タブ区切り値をパースするには `delimiter` を `\t` に設定します。
- **`trimValues`**（デフォルト `true`）はヘッダー名とセル値の前後の空白を除去します。**引用符で囲まれたフィールド内も含みます**（`" padded "` → `padded`）。RFC 4180 では引用符で囲まれた空白はデータとして扱われるため、そのまま保持するには `trimValues: false` を設定します。
- **`jsonToCsv`** はオブジェクト（または配列）の配列から CSV テキストを構築します。列順は `converterColumns` が指定されている場合はそれに従い、それ以外の場合は最初のオブジェクトのキーから推測されます。区切り文字、引用符、改行を含む値は自動的に引用符で囲まれます。 有効な JSON でないテキストソース（1 行に 1 オブジェクトの NDJSON や、`"text"` や `123` のような単一の JSON 値など）は、空の CSV を返す代わりにノードを失敗させます。先頭の UTF-8 BOM は無視されます。
- **`xmlToJson`** は XML をオブジェクトにパースします。属性は `@` プレフィックスを使用し、属性と混在するテキストは `#text` を使用します。繰り返される兄弟要素は配列になります。XML エンティティ展開は無効化されています。
- **`jsonToXml`** はオブジェクトを XML ドキュメントにシリアライズします。オブジェクトは最上位のキーをちょうど 1 つ持つ必要があり、それが XML ルート要素になります。子要素と並んで属性とテキストを生成するには、`xmlToJson` と同じ `@attribute` および `#text` の規約を使用します。
- **`imageToText`** は単一の画像（PNG、JPEG、TIFF、WebP、BMP）に対して Tesseract を実行します。
- **`pdfToText`** は選択した各ページを `ocrDpi` でラスタライズし、認識します。すべてのページが OCR を経由するため、テキストレイヤーが完全に正常なデジタル PDF であってもピクセルから再読み取りされます。これによりスキャン文書とデジタル文書が同一の挙動を示しますが、その代償として速度が犠牲になるため、長いファイルでは `ocrPageRange` を絞ってください。
- **`audioToText`** は音声ファイル内のスピーチを文字起こしします（mp3、wav、ogg、opus、flac。WhatsApp の音声メモは `.opus` ファイルです）。認識は Whisper モデルを使って Heym インスタンス自体で実行されるため、音声が外部に出ることはなく、認証情報も不要です。1 つの多言語モデルが約 100 言語をカバーし、話されている言語を検出します。録音は最長 30 分までです。
- **`fileConvert`** はソースファイルを別フォーマットに書き換え、結果を**新しい** Drive ファイルとして保存します。元のファイルは決して変更されません。ドキュメントは pandoc、画像は Pillow、JSON から CSV へは Python の csv ライターを経由します。画像をドキュメントに、ドキュメントを画像に変換することはできません。画像からテキストを読み取るには `imageToText` を使用してください。

## ファイルの取り込み

ファイル変換はパスや URL ではなく Heym Drive から読み込むため、ファイルは事前に保存されている必要があります。一般的な 3 つの連携例：

- **[File upload trigger](./file-upload-trigger-node.md) → Converter** — `converterFileId` を `$Upload.file.id` に指定します。
- **[Drive](./drive-node.md)（`downloadUrl`）→ Converter** — リモートファイルを Drive に取得し、`$Download.id` を渡します。
- **[Agent](./agent-node.md) → Converter** — ファイルを書き出すスキルは、それを `$reportAgent._generated_files[0].id` として公開します。

`converterFileId` はファイルオブジェクト全体（`$Upload.file`）や Heym のダウンロード URL も受け付けます。いずれの場合もファイル id が抽出されます。ファイルは、ご自身が所有するもの、またはチームメイトが共有したものである必要があります。
## 言語

`auto`（デフォルト）は、まず Tesseract の文字方向および文字体系の検出を実行し、検出された文字体系に対してインストール済みの最適なモデルを選択します。`Latin` や `Cyrillic` といった文字体系モデルは、その文字体系で書かれたあらゆる言語を読み取るため、auto はどちらがトルコ語でどちらが英語かを指定されなくても、トルコ語の請求書と英語の請求書を処理できます。

言語を明示する方が、それが分かっている場合にはより正確です。単一のコード（`tur`）を使用するか、混在した文書には複数のコードを `+` で結合します（`eng+tur`）。言語を増やすほど認識は遅くなり、わずかにノイズも増えるため、リストは短く保ってください。コードは、対応する言語データがバックエンドにインストールされている場合にのみ機能します。存在しない言語を選択すると、ノードに利用可能な言語が一覧表示されます。

すべての Heym イメージには、`osd`、英語、トルコ語、ドイツ語、フランス語、スペイン語、イタリア語、ポルトガル語、オランダ語、ロシア語、アラビア語、簡体字中国語、日本語、韓国語、および Latin、Cyrillic、Arabic、HanS、Japanese、Hangul の各文字体系モデルが同梱されています。

## 音声の文字起こし

`audioToText` は Heym Drive から録音を読み取り、話された内容を返します。典型的な入力元は、[File upload trigger](./file-upload-trigger-node.md) 経由で届いた音声メモ、[Drive](./drive-node.md) ノードで取得した通話録音、または [Slack](./slack-node.md) ノードがダウンロードしたファイルです。

`sttLanguage` を `auto` のままにすると、モデルがスピーチの最初の数秒から言語を判定し、`$label.language` として報告します。言語が分かっている場合は指定してください。短いクリップや、無音や音楽で始まる録音は、検出が誤る可能性が最も高いケースです。コードは Whisper が使用する 2 文字のコードで、`en`、`tr`、`de`、`es`、`fr`、`ar`、`zh`、`ja` などです。

文字起こしは 1 つの文字列として `$label.result` に、タイムスタンプ付きの部分として `$label.segments` に返されます。これは字幕や、あることが話された瞬間を引用する場合に必要な形式です。精度は録音に依存します。マイクに近い明瞭なスピーチは良好に文字起こしされますが、声の重なり、背景ノイズ、人名や製品用語などは誤りが現れやすい箇所です。要約や整形済みのバージョンが必要な場合は、文字起こしを [LLM](./llm-node.md) または [Agent](./agent-node.md) ノードに渡してください。

文字起こしは CPU を消費する処理です。数コアでは録音自体の長さの数分の一の時間がかかり、小さなインスタンスではさらに長くかかると見込んでください。30 分を超えるファイルは拒否されるため、長い録音は先に分割してください。

## エンコーディング

認識されたテキストは UTF-8 であり、Tesseract が生成したすべての文字を保持します。`ocrNormalizeUnicode`（デフォルトで有効）は NFC 正規化を適用するため、`s` と結合セディーユとして書かれた文字は単一の `ş` になります。この 2 つの形式は比較やデータベース検索において等価ではないため、有効のままにしておくことをお勧めします。

`ocrEncoding` は、ダウンストリームの何かが Unicode の全範囲を保存できない場合にのみ重要です。`cp1254` や `iso-8859-9` を選択すると、トルコ語のテキストをそのまま保持しつつ、結果がその文字セットに収まることを保証します。`latin-1` と `ascii` はより狭く、表現できない文字を `?` に置き換えます。対象システムに強制されない限り、`utf-8` のままにしてください。

## 出力

`csvToJson`、`jsonToCsv`、`xmlToJson`、`jsonToXml` は `$label.result` と `$label.conversion` を返します。OCR 変換では以下が追加されます：

| フィールド | 説明 |
|-------|-------------|
| `$label.result` | 抽出された全文。ページは空行で結合されます |
| `$label.language` | 実際に実行されたモデル（`auto` が何を選択したかを確認するのに便利です） |
| `$label.encoding` | テキストが正規化された文字セット |
| `$label.page_count` | 認識されたページ数 |
| `$label.pages` | ページ単位の処理用の `{ page, text }` の配列 |
| `$label.file` | ソースファイルの `{ id, filename, mime_type, size_bytes }` |

`audioToText` は以下を追加します：

| フィールド | 説明 |
|-------|-------------|
| `$label.result` | 文字起こし全文 |
| `$label.language` | 検出された言語コード、または選択したコード |
| `$label.duration_seconds` | 録音の長さ |
| `$label.segments` | 秒単位の時刻を持つ `{ start, end, text }` の配列 |
| `$label.file` | ソースファイルの `{ id, filename, mime_type, size_bytes }` |

`fileConvert` は代わりに新しいファイルを返します：

| フィールド | 説明 |
|-------|-------------|
| `$label.id` | 新しく保存されたファイルの UUID |
| `$label.filename` | 変換後のファイル名。ベース名は保持され、拡張子が置き換えられます |
| `$label.mime_type` | 新しいファイルの MIME タイプ |
| `$label.size_bytes` | 新しいファイルのサイズ |
| `$label.download_url` | 新しいファイルの Drive ダウンロード URL |
| `$label.source_file` | 変換されたファイルのメタデータ |

## 例

```json
{
  "type": "converter",
  "data": {
    "label": "toRows",
    "conversion": "csvToJson",
    "source": "$userInput.body.text",
    "delimiter": ",",
    "hasHeader": true
  }
}
```

入力 `name,age\nAda,36` に対して、ダウンストリームのノードは `$toRows.result`（`[{ "name": "Ada", "age": "36" }]`）を介して解析された行にアクセスします。

XML を JSON に変換する場合：

```json
{
  "type": "converter",
  "data": {
    "label": "xmlToObject",
    "conversion": "xmlToJson",
    "source": "$webhook.body"
  }
}
```

`<person id="1"><name>Ada</name></person>` に対して、`$xmlToObject.result` は `{ "person": { "@id": "1", "name": "Ada" } }` になります。XML を作成するには、そのオブジェクトを `conversion: "jsonToXml"` を指定した 2 番目の Converter ノードに渡します。

ファイルアップロード Trigger を介してアップロードされたスキャン済み請求書を読み取る場合：

```json
{
  "type": "converter",
  "data": {
    "label": "readInvoice",
    "conversion": "pdfToText",
    "converterFileId": "$Upload.file.id",
    "ocrLanguage": "tur",
    "ocrEncoding": "utf-8",
    "ocrDpi": 300,
    "ocrPageRange": "1-3"
  }
}
```

ダウンストリームの [Agent](./agent-node.md) または [LLM](./llm-node.md) ノードは、`$readInvoice.result` から構造化フィールドを抽出できます。

ファイルアップロード Trigger 経由でアップロードされた音声メモの文字起こし：

```json
{
  "type": "converter",
  "data": {
    "label": "transcribe",
    "conversion": "audioToText",
    "converterFileId": "$audio.file.id",
    "sttLanguage": "auto"
  }
}
```

`$transcribe.result` に文字起こしが、`$transcribe.language` に検出された言語が格納され、メモを要約またはルーティングする LLM ノードですぐに使用できます。

Agent の markdown レポートを PDF に変換する場合：

```json
{
  "type": "converter",
  "data": {
    "label": "convertDoc",
    "conversion": "fileConvert",
    "converterFileId": "$reportAgent._generated_files[0].id",
    "converterTargetFormat": "pdf"
  }
}
```

ダウンストリームのノードは `$convertDoc.download_url` を読み取って PDF を共有するか、`$convertDoc.id` を読み取って [Drive](./drive-node.md) で作業を続けます。

## 要件

OCR は `tesseract` と poppler の `pdftoppm` を呼び出し、ドキュメント変換には pandoc を使用し、音声の文字起こしは Whisper モデルを実行します。これらはすべて、`run.sh`、docker-compose、Docker または Kubernetes 上の単一リリースイメージを含む、Heym を実行するあらゆる方法に同梱されているため、設定するものは何もありません。ページ制限、タイムアウト、最大 DPI、最大録音長は設定項目ではなく、固定のプラットフォーム値です。

## 関連

- [Set](./set-node.md) – 個々のフィールドの変換とマッピング
- [JSON output mapper](./json-output-mapper-node.md) – JSON レスポンスオブジェクトの構築
- [File upload trigger](./file-upload-trigger-node.md) – Heym Drive へのファイルの受け入れ
- [Drive](./drive-node.md) – ファイルの保存、取得、共有
- [Node Types](../reference/node-types.md) – すべてのノードタイプの概要
- [Expression DSL](../reference/expression-dsl.md) – 関数と構文
