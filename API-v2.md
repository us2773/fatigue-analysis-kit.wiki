# 動画分析API v2（最新）

動画を分析し、成功した測定を利用者ごとに保存します。Tkinterでは利用者を選択し、撮影した動画または既存の動画を送信します。

## 共通事項

- 同じPCでローカル公開する場合のベースURLは `http://127.0.0.1:8000` です。別のPCからはサーバーの公開アドレスを使います。
- `sample` モードは固定のサンプル値を返し、`real` モードは動画を実際に分析します。分析応答のヘッダー `X-Analysis-Mode` に実行モードが入ります。
- 起動と設定は [[開発・運用コマンド集]] を参照してください。
- JSONを送る操作では `Content-Type: application/json` を指定します。利用者と測定の保存先は分析モードごとに分かれています。

## エンドポイント一覧

| メソッド | パス | 用途 |
| --- | --- | --- |
| GET | `/health` | 稼働状態と実行モードを取得する |
| GET | `/v2/users` | 利用者一覧を取得する |
| GET | `/v2/users/{user_id}/measurements` | 測定履歴と基準測定IDを取得する |
| POST | `/v2/users` | 利用者を登録する |
| POST | `/v2/analyses` | 動画を分析し、成功した測定を保存する |
| PUT | `/v2/users/{user_id}/baseline` | 基準表情に使う測定を設定する |

## API詳細

### GET /health — 稼働確認

リクエスト本文は不要です。HTTP 200で現在のモードと指定可能なパイプラインを返します。実分析モードの例を示します。

```json
{
  "status": "ok",
  "analysis_mode": "real",
  "pipelines": [
    "daily",
    "analyze"
  ]
}
```

### GET /v2/users — 利用者一覧

登録済みの利用者を取得します。リクエスト本文は不要です。HTTP 200で `users` 配列を返します。未登録の場合は空配列です。選択した利用者の `user_id` を動画送信に使います。

```json
{
  "users": [
    {
      "user_id": "b1d03cd019124766bfb8640108caaf52",
      "name": "利用者A"
    }
  ]
}
```

### GET /v2/users/{user_id}/measurements — 測定履歴

パスに利用者IDを指定します。HTTP 200で、撮影日時が新しい順の測定一覧と、現在の基準測定IDを返します。履歴が空なら `measurements` は空配列、基準が未設定なら `baseline_measurement_id` は `null` です。利用者が見つからない場合は HTTP 404 / `USER_NOT_FOUND` です。

```json
{
  "measurements": [
    {
      "measurement_id": "9bc9d24458054f5ba7e1b29858351c12",
      "captured_at": "2026-12-04T00:15:00Z"
    }
  ],
  "baseline_measurement_id": null
}
```

### POST /v2/users — 利用者登録

リクエスト本文は JSON です。`name` は必須の表示名で、前後の空白を除いて1〜100文字です。同名の利用者がいる場合は HTTP 409 / `USER_NAME_EXISTS` を返します。別人として登録するときは、省略可能な真偽値 `allow_duplicate` を `true` にして再送します。既定は `false` です。

**リクエスト例**

```json
{
  "name": "利用者A"
}
```

**レスポンス例（HTTP 201）**

```json
{
  "user_id": "b1d03cd019124766bfb8640108caaf52",
  "name": "利用者A"
}
```

### POST /v2/analyses — 動画分析

登録済みの利用者の動画を1本送ります。撮影日時はUTCにそろえて保存します。

#### リクエスト

| 項目 | 指定場所 | 必須 | 形式・値 |
| --- | --- | --- | --- |
| `pipeline` | クエリ | 必須 | `daily`。実分析モードでは `analyze` も指定可 |
| `user_id` | クエリ | 必須 | 登録済みの利用者ID |
| `captured_at` | クエリ | 必須 | 時差付きの撮影日時。例 `2026-12-04T00:15:00Z` |
| `Content-Type` | ヘッダー | 必須 | MP4は `video/mp4`、MOVは `video/quicktime` |
| 動画 | 本文 | 必須 | ファイルのバイナリを直接送信。容量上限の既定値は256 MiB |

クエリ項目は表にあるものを1つずつ指定します。日時に `+09:00` を使うときは、URL内の `+` を `%2B` にエンコードします。次の例の `user_id` は登録済みのIDに置き換えてください。Windows PowerShellでは `curl.exe` を使います。

```bash
curl --fail-with-body 'http://127.0.0.1:8000/v2/analyses?pipeline=daily&user_id=b1d03cd019124766bfb8640108caaf52&captured_at=2026-12-04T00:15:00Z' -H 'Content-Type: video/mp4' --data-binary '@sample.mp4'
```

#### レスポンス

HTTP 200の場合も `status` を確認します。`succeeded` はすべての特徴量に値があり、`partial` は一部のみ、`failed` は分析に失敗したことを示します。成功して測定を保存した場合のみ `measurement` が入り、`measurement_id` は `analysis_id` と同じ値です。

**サンプルモードでの成功例**

```json
{
  "schema_version": "2.0",
  "analysis_id": "9bc9d24458054f5ba7e1b29858351c12",
  "status": "succeeded",
  "result": {
    "features": [
      {
        "id": "AU02_trend_mean",
        "label": "AU02 トレンド平均",
        "value": 2.18,
        "describe": null,
        "error": null
      }
    ],
    "summary": {
      "message": null,
      "advise": null
    }
  },
  "error": null,
  "metadata": {
    "pipeline": "daily",
    "analysis_version": "sample-v1",
    "parameter_set_id": null
  },
  "measurement": {
    "measurement_id": "9bc9d24458054f5ba7e1b29858351c12",
    "user_id": "b1d03cd019124766bfb8640108caaf52",
    "captured_at": "2026-12-04T00:15:00Z"
  }
}
```

| フィールド | 型 | 意味 |
| --- | --- | --- |
| `schema_version` | 文字列 | この応答では `2.0` |
| `analysis_id` | 文字列 | サーバーが依頼ごとに発行するID。工程ログの特定にも使う |
| `status` | 文字列 | 分析の成否 |
| `result` | オブジェクトまたはnull | 分析結果。`features` 配列に特徴量のID、表示名、数値などが入る。算出できない値はnull |
| `error` | オブジェクトまたはnull | 失敗時の `code`、`message`、`stage`、`detail`。成功時はnull |
| `metadata` | オブジェクト | パイプライン、分析の版、パラメーターセットID。未設定の項目はnull |
| `measurement` | オブジェクトまたはnull | 保存した測定のID、利用者ID、UTCの撮影日時。保存されなければnull |

### PUT /v2/users/{user_id}/baseline — 基準表情の設定

パスに利用者ID、JSON本文の `measurement_id` にその利用者の測定IDを指定します。設定済みの基準表情があれば更新します。HTTP 200では設定した測定IDが同じ形式で返ります。対象の測定がその利用者の履歴にない場合は HTTP 404 / `MEASUREMENT_NOT_FOUND` です。

**リクエスト・レスポンス例**

```json
{
  "measurement_id": "9bc9d24458054f5ba7e1b29858351c12"
}
```

## 主なエラー

動画分析のエラーでは、応答本文の `error.code` と `error.stage` を確認します。

| HTTP | コード | 意味・対処 |
| --- | --- | --- |
| 400 | `INVALID_PIPELINE` | `GET /health` が返すパイプラインを1つ指定する |
| 400 | `INVALID_ANALYSIS_REQUEST` / `INVALID_CAPTURED_AT` | クエリの必須項目と、撮影日時の形式・時差を確認する |
| 404 | `USER_NOT_FOUND` / `MEASUREMENT_NOT_FOUND` | 利用者IDと対象の測定を確認する |
| 409 | `SERVER_BUSY` / `PENDING_VIDEO_EXISTS` | 処理中なら終了後に再送する。未処理動画が残っている場合は運用コマンド集を参照する |
| 413 / 415 | `VIDEO_TOO_LARGE` / `UNSUPPORTED_MEDIA_TYPE` | 動画容量またはContent-Typeを確認する |
| 422 | `INVALID_VIDEO` | 動画ストリームを読み取れるファイルを指定する |
| 500 / 504 | `ANALYSIS_FAILED` / `ANALYSIS_TIMEOUT` | 分析の失敗またはタイムアウト。分析IDと工程名でログを確認する |

利用者登録で表示名が重複すると HTTP 409 / `USER_NAME_EXISTS` を返します。利用者登録・基準設定のJSON本文が入力条件に合わない場合は HTTP 422 を返し、`detail` に検証エラーが入ります。
