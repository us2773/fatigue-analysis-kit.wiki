# 動画分析API v1（レガシーAPI）

既存クライアントから動画を送信し、分析結果を受け取るためのAPIです。利用者別の測定保存・履歴取得には [v2](API-v2) を使います。

## 共通事項

- 同じPCでローカル公開する場合のベースURLは `http://127.0.0.1:8000` です。別のPCからはサーバーの公開アドレスを使います。
- `sample` モードは固定のサンプル値を返し、`real` モードは動画を実際に分析します。分析応答のヘッダー `X-Analysis-Mode` に実行モードが入ります。
- 起動と設定は [[開発・運用コマンド集]] を参照してください。

## エンドポイント一覧

| メソッド | パス | 用途 |
| --- | --- | --- |
| GET | `/health` | 稼働状態と実行モードを取得する |
| POST | `/v1/analyses` | 動画を分析する |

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

### POST /v1/analyses — 動画分析

動画を1本送ります。分析が終了すると、同じリクエストへの応答として特徴量が返ります。

#### リクエスト

| 項目 | 指定場所 | 必須 | 形式・値 |
| --- | --- | --- | --- |
| `pipeline` | クエリ | 必須 | `daily`。実分析モードでは `analyze` も指定可 |
| `Content-Type` | ヘッダー | 必須 | MP4は `video/mp4`、MOVは `video/quicktime` |
| 動画 | 本文 | 必須 | ファイルのバイナリを直接送信。容量上限の既定値は256 MiB |

クエリ項目は表にあるものを1つずつ指定します。Windows PowerShellでは `curl.exe` を使います。

```bash
curl --fail-with-body 'http://127.0.0.1:8000/v1/analyses?pipeline=daily' -H 'Content-Type: video/mp4' --data-binary '@sample.mp4'
```

#### レスポンス

HTTP 200の場合も `status` を確認します。`succeeded` はすべての特徴量に値があり、`partial` は一部のみ、`failed` は分析に失敗したことを示します。

**サンプルモードでの成功例**

```json
{
  "schema_version": "1.0",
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
  }
}
```

| フィールド | 型 | 意味 |
| --- | --- | --- |
| `schema_version` | 文字列 | この応答では `1.0` |
| `analysis_id` | 文字列 | サーバーが依頼ごとに発行するID。工程ログの特定にも使う |
| `status` | 文字列 | 分析の成否 |
| `result` | オブジェクトまたはnull | 分析結果。`features` 配列に特徴量のID、表示名、数値などが入る。算出できない値はnull |
| `error` | オブジェクトまたはnull | 失敗時の `code`、`message`、`stage`、`detail`。成功時はnull |
| `metadata` | オブジェクト | パイプライン、分析の版、パラメーターセットID。未設定の項目はnull |

## 主なエラー

動画分析のエラーでは、応答本文の `error.code` と `error.stage` を確認します。

| HTTP | コード | 意味・対処 |
| --- | --- | --- |
| 400 | `INVALID_PIPELINE` | `GET /health` が返すパイプラインを1つ指定する |
| 409 | `SERVER_BUSY` / `PENDING_VIDEO_EXISTS` | 処理中なら終了後に再送する。未処理動画が残っている場合は運用コマンド集を参照する |
| 413 / 415 | `VIDEO_TOO_LARGE` / `UNSUPPORTED_MEDIA_TYPE` | 動画容量またはContent-Typeを確認する |
| 422 | `INVALID_VIDEO` | 動画ストリームを読み取れるファイルを指定する |
| 500 / 504 | `ANALYSIS_FAILED` / `ANALYSIS_TIMEOUT` | 分析の失敗またはタイムアウト。分析IDと工程名でログを確認する |
