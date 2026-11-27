# アーキテクチャと責任境界

公開版が収録するv1.0基盤とv1.1 CSV拡張の構成。図のAWS経路は開発時の配備構成を示す。公開版の中継先は例示URL。

```mermaid
flowchart TB
  subgraph PC[個人PC]
    UI[ブラウザ / 履歴はメモリ内]
    Relay[local_web / Host・Origin・CSRF]
    Docs[DocumentManager / 選択と削除の競合制御]
    DB[(SQLite / 削除メタデータ)]
    UI --> Relay --> Docs --> DB
  end
  subgraph AWS[開発時のAWS配備]
    URL[Function URL / AWS_IAM]
    Entry[Lambda ARM64 / Mangum]
    API[FastAPI / 入力制限]
    Harness[Harness / backend選択]
    Secret[Secrets Manager]
    URL --> Entry --> API --> Harness
    Secret -->|AWSCURRENT| OpenAIAdapter[OpenAIアダプター]
  end
  Relay -->|固定URL / SigV4 HTTPS| URL
  Harness --> OpenAIAdapter --> OpenAI[OpenAI Responses API]
  Harness -.-> Mock[Mock adapter]
  Harness -.-> Bedrock[Bedrock adapter]
  Docs -->|固定OpenAIエンドポイント / ローカルキー| Files[Files / Vector Stores]
  OpenAI -->|File Search / 選択IDフィルター| Files
```

| モジュール | 責任 |
|---|---|
| `app/main.py` / `app/api/chat.py` | FastAPI入口、型・入力制限、HTTP応答・一般化エラー |
| `app/conversation.py` / `app/file_search.py` | 履歴・role・容量、Store許可、共通出典形式 |
| `app/harness/core.py` | Mock / OpenAI / Bedrockの選択。HTTPや画面から独立 |
| `app/harness/openai_api.py` | 認証取得、Responses通信、文書の存在確認、回答と出典の変換 |
| `app/lambda_handler.py` | MangumによるLambdaイベントとASGIの接続 |
| `local_web/server.py` | localhost配信、CSRF、標準AWS認証、SigV4、固定先への転送 |
| `local_web/documents.py` | 登録・一覧・状態・選択・削除とクライアント抽象化 |
| `local_web/deletion_store.py` | Store ID + File IDを一意にした削除状態。sqlite3を使用 |
| `local_web/csv_documents.py` | v1.1の検証・TXT変換。Lambdaイメージには含まない |

## 認証と認可

- localhost中継はループバック接続とHost・Originを検証し、POSTにはセッションCookieとCSRFヘッダーを求める。ブラウザのセッションは個人PC内の操作を守る仕組み。利用者識別や文書の所有権は扱わない。
- 配備定義ではFunction URLに`AWS_IAM`を指定し、中継はboto3の資格情報を使って要求をSigV4署名する。署名とIAM権限はAWS側で検証される。ローカルで単体起動したFastAPIの`/chat`はこの認証境界の外にあるため、Mockデモはループバックで待ち受ける。
- SAMではBedrockの呼出権限をBedrockモードに限り、明示したモデル・プロファイル等のARNに絞る。専用Secretの読み取り権限は、OpenAIモードで専用Secretを作成する場合にそのリソースだけへ付与する。既存Secretを参照する構成では、実行ロールに対象Secretの読み取り権限が必要。
- 許可されたStoreと、リクエストの明示的な文書IDで検索を絞る。利用者別の文書割当とCognito認証は後続版で追加した。 [環境別の機能](releases/release-organization.md)

## 保存先と検索範囲

会話履歴はブラウザメモリ内で保持し、チャット要求に含めて送信する。OpenAIキーはローカル環境変数、LambdaではSecrets Managerから取得する。登録した文書はOpenAIへ送信され、FilesとVector Storeで管理される。
SQLiteには文書本文・会話・キーを保存せず、ID・表示名・削除状態等の制御メタデータを保存する。
表示名も私的情報になり得るためDB全体を公開対象外とする。

Store許可と明示的な文書IDをサーバーで検証し、ID属性を検索フィルターに指定する。
File SearchはOpenAI固有の機能であり、Bedrockへ同じ検索をそのまま移せる共通実装ではない。

## 削除の状態遷移

```mermaid
stateDiagram-v2
  [*] --> deleting: SQLiteへ開始を確定
  deleting --> complete: detach受理・関連付け404を確認
  deleting --> unconfirmed: 反映未確認・中断
  unconfirmed --> deleting: 明示的に照合・再開
  complete --> [*]
```

元ファイル削除モードでは、他用途不使用の確認と元Filesの404確認も必要。
実クライアントで他用途不使用を証明できない場合は元ファイル削除を拒否する。
`complete / detached=true`は元ファイル消去と同義ではない。
再起動時には既存の削除記録を読み込み、対象文書のローカル検索を拒否する。保留中の削除は利用者が明示的に照合・再開する。
プロセス内ロックとSQLiteの`BEGIN IMMEDIATE`で、同じDBを使う中継間の検索と削除を直列化する。状態DBが利用できない場合、文書操作は503で停止する。
LambdaはローカルDBを参照できない。Lambda直接呼び出しと別のDBを使う中継には、ローカルの削除開始状態が共有されない。

## 拡張時の境界

汎用ツール実行と在庫書き換えは[v0.5の設計段階](v0.5-design.md)。文書内の指示への対策と回答の正確性は、検索対象の制限とは別の課題。後続版のモデル選択、利用者別認可、PWAは[環境別の機能とバージョン](releases/release-organization.md)を参照。
