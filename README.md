# Personal LLM System

個人の資料を参照しながら質問できる、Python / FastAPIとAWS Lambdaを使ったLLMアプリです。通常のチャットに加え、選んだ文書だけを検索し、回答に出典を表示できます。文書を検索対象から外す際は、外部サービスへの変更要求より先にローカルへ削除状態を記録し、中継を再起動しても対象文書への検索を拒否します。

## 開発の目的

既存のLLMを使いながら、自分の資料をどこに保存し、どの文書を回答に使い、いつ検索対象から外すかをアプリ側で制御するために開発しました。将来、モデルや機能を追加する際に、画面やHTTP APIを作り直さずに済むよう、入力処理・推論先の選択・外部API連携の責任を分けました。日常的な開発と回帰確認には、資格情報や推論費用が不要なMockを使えます。

## 主な機能

| 機能 | 公開ソースで確認できる範囲 |
|---|---|
| チャット・会話履歴 | ブラウザのメモリに履歴を保持し、上限内で次のターンに渡します。 |
| 推論先・モデルの設定 | `HARNESS_BACKEND`でMock・OpenAI・Bedrockを選択します。実モデルのIDは実行環境で設定します。公開UIにモデル選択画面はありません。 |
| 文書検索（RAG）・出典表示 | OpenAI File Searchを使い、許可されたVector Store内の選択文書に検索を絞ります。 |
| 文書管理 | PDF・TXT・Markdown・CSVの登録、索引状態の確認、検索対象の選択、Vector Storeからの関連付け解除に対応します。 |
| CSV処理 | UTF-8（BOM付きも可）のCSVを検証し、行・列・値を残したTXTに変換して検索に使います。 |
| 削除状態の管理 | SQLiteに削除開始を記録して検索を拒否し、外部APIの応答と反映確認を別々に管理します。 |

## 構成と技術選定

```mermaid
flowchart LR
  UI["ブラウザ / HTML・CSS・JavaScript"] --> Relay["localhost中継"]
  Relay -->|SigV4| Lambda["Function URL / AWS_IAM → Lambda"]
  Lambda --> API["Mangum → FastAPI"]
  API --> H["Harness"]
  H --> OpenAI["OpenAI Responses API"]
  H --> Mock["Mock"]
  H --> Bedrock["Bedrockアダプター"]
  Relay -->|文書管理| Store["OpenAI Files / Vector Stores"]
  OpenAI -->|File Search| Store
  Relay --> SQLite[("SQLite / 削除状態")]
```

図は配備・検証時の経路です。公開版の中継先には例示URLを設定しています。

| 技術 | 採用した理由 |
|---|---|
| Python・FastAPI・Pydantic | HTTP処理と入力の型・容量制限をまとめ、推論先の変更をAPI層から切り離すため。 |
| Lambda・Mangum・AWS SAM | 同じFastAPIアプリをクラウドでも実行し、実行環境と権限をテンプレートで管理するため。 |
| HTML・CSS・JavaScriptとlocalhost中継 | 個人PCのブラウザで操作し、AWS署名と外部APIへの接続をPython側で扱うため。 |
| OpenAI File Search | 独自の検索基盤を運用せずに文書検索と出典表示を組み込むため。文書の外部保存と利用料金が伴います。 |
| SQLite | 個人PCで削除状態を永続化し、再起動後にも検索可否を判定するため。 |

BackendがHTTPと入力検証、Harnessが推論先の選択、アダプターがサービス固有の認証・通信・応答変換を担当します。削除では、DELETEの成功応答を受けた後に個別GETで関連付けの消失を確認します。確認が中断した場合は状態を残し、再起動時の自動再送を避けます。 [構成と状態遷移](docs/architecture.md) · [設計判断とトレードオフ](docs/design-decisions.md)

## セキュリティとデータ管理

- ローカル中継はループバックで待ち受け、Host・OriginとPOSTのCSRFトークンを検証します。配備時のFunction URLはIAM認証を要求し、中継がSigV4で署名します。
- 公開版の文書アクセス制御は個人利用を前提としたStoreの許可リストと明示的な文書選択です。利用者ごとの割当は後続開発側の対象です。
- AWS資格情報は中継に留め、LambdaのOpenAIキーはSecrets Managerから取得します。ローカルでOpenAIへ直接接続する処理は環境変数からキーを取得します。
- チャット本文のリクエストは16 KiBまで、文書は5 MiBまでです。SQLiteが保持するのは削除の制御情報で、会話や文書本文は保存しません。LambdaからローカルSQLiteは参照できないため、削除開始時の即時拒否は中継経由で有効です。

[認証・認可と保存先の詳細](docs/architecture.md) · [公開版の匿名化](docs/portfolio/publication-security.md)

## 担当範囲とAIの活用

私が担当したのは、個人利用の要件と費用・操作範囲の整理、層分離・認証経路・状態管理方式の選定、検証方針と配備・再開条件の判断です。AIを使ってコードやテストを実装・修正し、ログを調査しました。AWSの権限とキー設定は自分で行い、画面で応答と出典を確認し、中継を再起動して削除状態が維持されることを検証しました。 [担当範囲の詳細](docs/portfolio/contributions.md)

## テストと検証

2026-11-27に公開版をオフラインで再検証し、Python 271件、Node.jsのUIテスト10件が成功しました。入力制限、認証情報が使えない場合の処理、タイムアウト、SQLite障害と削除競合、CSV変換を含みます。開発環境の実E2Eでは、AWS経由の会話と架空CSV由来の文書検索・出典、関連付け解除後の検索拒否を確認しました。Bedrockの実モデル推論は確認記録がなく、アダプターを模擬クライアントで検証しています。 [実行条件・再検証結果・実E2E記録](docs/portfolio/verification.md)

## ローカルデモ（Mock）

Pythonの依存関係を準備し、PowerShellで次を実行します。

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
$env:HARNESS_BACKEND = 'mock'
.\.venv\Scripts\python.exe -B -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

別のPowerShellから送信します。期待する応答は `{"response":"Mock: hello"}` です。起動中のAPI仕様は `http://127.0.0.1:8000/docs` で確認できます。

```powershell
Invoke-RestMethod -Method Post -Uri 'http://127.0.0.1:8000/chat' -ContentType 'application/json' -Body '{"message":"hello"}'
```

Mockは入力を所定の形式で返します。公開版のWeb UIは `.\.venv\Scripts\python.exe -B -m local_web.server` で起動し、`http://127.0.0.1:8765/` で画面を確認できます。チャット転送先が `example.invalid` のため、クローン直後に応答まで確認できるのは上記のMock APIです。実推論には利用先の資格情報とモデル設定が、実文書検索にはOpenAIキーと許可されたVector Storeが必要です。

## 公開版の範囲と今後の課題

このリポジトリは、開発版のv1.0基盤とv1.1のCSV拡張を収録した公開スナップショットです。実環境への接続先・資格情報・稼働DB・スクリーンショットは収録していません。後続の開発環境にはCognitoログイン、利用者別認可、DynamoDBによる所有権管理、UIのモデル切替、PWA用アセットの実装と検証記録があります。 [環境別の機能とバージョン](docs/releases/release-organization.md)

残る課題には、利用量・費用の計測、依存関係の固定とCI、文書に含まれる指示への対策、後続開発での段階的削除とPWA実機インストールの検証があります。業務ツール実行と厳密なCSV集計は設計・拡張の範囲です。 [資料ガイド](docs/README.md)
