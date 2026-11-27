# テストと検証結果

## 保存済みの自動テスト

| 実行日（JST） | 対象 | Python | Node.js UI |
|---|---|---|---|
| 2026-10-17 | v1.0基盤のみ | 238件成功 | 8件成功 |
| 2026-10-17 | 開発版のCSV拡張込み | 271件成功 | 10件成功 |
| 2026-10-18 | 開発版 `aaca836`（CSV拡張込み）の再実行 | 271件成功、警告1件、9.07秒 | 10件成功 |
| 2026-10-18 | 匿名化した公開スナップショット | 271件成功、警告1件、7.73秒 | 10件成功、失敗・スキップなし |

2026-10-17の内訳と配備ソースとの照合結果は[リリース時の検証記録](../releases/release-validation.md)を参照。公開版の初回検証では、匿名化で疑似パスの末尾を変更したため出典のファイル名テストが1件失敗した。疑似パスの末尾を元の期待値に合わせ、処理と期待値を維持したまま全件成功した。警告はMangumのイベントループに関する `DeprecationWarning`。外部通信は差し替えクライアントを使い、SQLiteはテスト用一時DBを使用した。

## 公開版の再検証（2026-11-27）

対象は公開版の `1bbbcc0`。コマンドはリポジトリルートで実行する。

```powershell
.\.venv\Scripts\python.exe -B -m pytest -q -p no:cacheprovider
node --test tests/ui_history.cjs tests/ui_documents.cjs
```

| 項目 | 結果 |
|---|---|
| Python 3.13.14 / pytest 8.4.2 | 271件成功、Mangumのイベントループに関する既存警告1件、10.88秒。 |
| Node.js v24.18.0 | UIテスト10件成功、失敗・スキップなし。 |
| Mock APIをループバックで起動 | `POST /chat` が `{"response":"Mock: hello"}` を返し、`GET /docs` はHTTP 200。OpenAPIの `info.version` は `0.1.0`。 |

AWSのインスタンスメタデータ取得を無効にし、テスト用の一時DBとMockを使用した。

## 自動テストで確認する項目

| 分野 | 確認項目 |
|---|---|
| API・会話履歴 | 通常チャット、空白・型・文字数、role、履歴件数、リクエスト本文容量、従来のmessage形式。 |
| 推論・Lambda | Mock / OpenAI / Bedrockの選択、Mangumイベント、Secret取得、プロバイダーの認証・クォータ・タイムアウト・異常応答。 |
| localhost中継 | Host・Origin・CSRFの拒否、SigV4付き固定先への要求生成、リダイレクト禁止、タイムアウト時の応答。 |
| RAG・文書管理 | 許可外Storeと文書ID未指定の拒否、ファイル形式・サイズ、索引状態と選択、出典形式。 |
| SQLite・削除 | 削除開始の先行保存、DB障害時の停止、同一DBを使う中継間の競合制御、反映遅延・再開・再起動後の拒否。 |
| CSV・UI | BOM・日本語・引用符・セル内改行、行列・サイズ、TXT変換。UIでは送信、履歴上限、出典表示、登録・削除・失敗時の表示。 |

UIテストはNode.jsでDOMとfetchを代替して実行する。テストカバレッジ率、負荷性能、全ブラウザ互換性は未測定。

## 実環境での検証記録

2026-10-17の個人用AWS環境と架空データで確認した。

1. Web UIからSigV4中継、Lambda、OpenAIを経由し、通常チャットと会話履歴を確認した。[通常チャット・履歴の記録](../deploy/v1.0-final-e2e-progress.md)
2. CSVをTXTに変換して実登録・索引化し、架空の値と出典ID・表示名を照合した。[CSV登録記録](../e2e/v1.1/aws-e2e-20261017-result.md) · [検索・出典の記録](../e2e/v1.1/file-search-resume-20261017-result.md)
3. Vector Storeの関連付け解除後に個別GETが404となり、元Filesのメタデータが残ることを確認した。中継を再起動しても同じSQLiteで削除状態が維持され、対象の文書GETとチャットPOSTが404となった。再起動後の確認は外部通信なしで実施した。[関連付け解除](../e2e/v1.1/detach-e2e-20261017-result.md) · [最終E2E](../deploy/v1.0-e2e-completion.md)

この一連の実E2EでResponsesへの推論要求は累計4回。実トークン数・請求額・内部File Search呼び出し回数は未取得。検索の判定には回答と出典を使った。SAM lint・ARM64ビルドの過去の成功は[開発履歴](../development-history.md)を参照。

公開版での実API再実行、Bedrockの実モデル推論、元Filesの完全削除、分散環境の競合、継続運用コストは未確認。Cognito、DynamoDB、PWAなど後続版の確認範囲は[環境別の機能とバージョン](../releases/release-organization.md)を参照。
