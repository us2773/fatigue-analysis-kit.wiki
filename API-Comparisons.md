# 測定比較API（v2）

保存済みの2測定から、表情の値・差・説明を返します。動画の再分析は行いません。[動画分析API v2](API-v2) とはレスポンスの構造が異なります。接続先・起動方法は [[開発・運用コマンド集]] を参照してください。

## 前回・基準比較

`GET /v2/users/{user_id}/measurements/{measurement_id}/comparisons`

本文は不要です。指定した測定をtargetとして、次の2比較をHTTP 200で返します。

- `previous`：同じ利用者の、targetより撮影日時が厳密に前の最新測定との比較。同時刻の候補が複数あれば測定ID降順で選択。
- `baseline`：その利用者に現在設定されている基準測定との比較。
- 比較元がない欄はnull。`advise` は当面null。前回と基準は別々に成否を判定。

例はfeaturesを1件に省略しています。実際は選定マップの全項目を順番どおり返します。

```json
{
  "measurement_id": "target-id",
  "previous": {
    "status": "succeeded",
    "reference": {"measurement_id": "reference-id", "captured_at": "2026-12-07T00:00:00Z"},
    "target": {"measurement_id": "target-id", "captured_at": "2026-12-08T00:00:00Z"},
    "features": [
      {
        "id": "AU04_trend_mean",
        "label": "AU04 トレンド平均",
        "reference": 1.0,
        "target": 2.0,
        "difference": 1.0,
        "describe": "前回より、かなり眉が下がり、眉間にしわが寄っています。"
      }
    ],
    "summary": null,
    "error": null,
    "metadata": {"selection_version": "261206_ddi", "warnings": []}
  },
  "baseline": null,
  "advise": null
}
```

## 任意の2測定の比較

`GET /v2/users/{user_id}/comparisons?reference_id=REFERENCE_ID&target_id=TARGET_ID&method=0`

| クエリ | 必須 | 意味 |
| --- | --- | --- |
| `reference_id` | 必須 | 比較元の測定ID |
| `target_id` | 必須 | 変化を見る測定ID |
| `method` | 任意 | 0=「前回より」（既定）、1=「普段と比べて」 |

HTTP 200で比較結果1件を直接返します。上の例の `previous` 内と同じ構造で、外側の `measurement_id`・`previous`・`baseline`・`advise` はありません。methodは文章の比較方法を指定し、測定の取得対象は常に指定した2つのIDです。

## 比較結果の項目

| 項目 | 意味 |
| --- | --- |
| `status` | `succeeded` または `failed`。比較にはpartialなし |
| `reference` / `target` | 比較元・比較先の測定IDと撮影日時 |
| `features` | 選定された全特徴量の配列。不変・逆方向でも省略しない |
| `features[].reference` / `target` | 取得できた数値。欠損などはnull |
| `features[].difference` | target-reference。丸めず返す。算出できなければnull |
| `features[].describe` | 説明文字列。説明がない場合はnull |
| `summary` | 結果要約用の枠。現在はnull（分析APIのsummaryオブジェクトとは別） |
| `error` | 正常時null。比較不能時はcode・message・feature_ids |
| `metadata.selection_version` | 読み出し時に用いた選定マップの版 |
| `metadata.warnings` | 条件の欠損・不一致。警告なしでも空配列 |

### 欠損と説明

選定値の欠損・非数値・非有限値、または差のオーバーフローが1件でもあれば、その比較はfailedです。取得できた値と算出可能な差は残し、全特徴量のdescribeをnullにします。error.codeは `FEATURE_VALUE_UNAVAILABLE`、error.feature_idsは該当する特徴量IDの配列です。比較不能と、正常に比較した結果説明がない場合は区別します。

正常時は疲労方向に変化した特徴量だけ説明を出します。既定の9特徴量マップでは不変閾値は0、程度は差の絶対値で選びます。

| 絶対差（疲労方向の変化） | 程度文言 |
| --- | --- |
| 0超〜0.01以下 | 少しだけ |
| 0.01超〜0.1以下 | 空文字 |
| 0.1超〜0.5以下 | かなり |
| 0.5超 | かなり |

不変閾値以下は不変、程度の等号は小さい側です。暫定の実験用設定であり、数値と文言は特徴量ごとにYAMLで変更できます。

### 分析条件の警告

| field | unknown | mismatch |
| --- | --- | --- |
| `pipeline` | 片方または両方が未設定 | 両方指定済みで値が異なる |
| `parameter_set_id` | 片方または両方が未設定 | 両方指定済みで値が異なる |
| `analysis_version` | 欠損では警告しない | 両方指定済みで値が異なる |

例：`{"field":"parameter_set_id","reason":"unknown"}`。警告だけでは比較を失敗させません。最新のサーバー設定を変えても、過去レコードの空欄は自動補正されません。

## 選定設定と保存値

APIは `api/config/selected_features_map/<version>/selected_features_map.yaml` を読みます。`FF_SELECTED_FEATURES_VERSION` の既定値は `261206_ddi`（9特徴量）です。旧 `FF_SELECTED_FEATURES_MAP` によるパス指定は使用できません。

選定マップを変更すると過去測定の比較・説明も変わります。値を再計算するのではなく、DBの保存値を選び直します。説明のない旧21特徴量マップ `261101_ddi` はdescribeがnullです。サンプルモードの1特徴量だけの測定では、既定9特徴量の比較に必要な値が不足するためfailedになります。

## HTTPエラー

- 404：対象測定がない、または指定した利用者に属さない場合。`error.code=MEASUREMENT_NOT_FOUND`。
- 422：任意比較で必須クエリがない、methodが0・1以外など。FastAPIのdetail形式。
- HTTP 200でも比較内のstatusがfailedの場合あり。前回・基準の各statusとerrorを確認してください。

比較GETの応答には `Cache-Control: no-store` を付けます。
