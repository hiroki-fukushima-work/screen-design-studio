# ターゲットプロジェクトで利用するConfin情報を記載するファイルです

Enum以外の定義

## ファイルの格納先

```text
プロジェクトフォルダ
└ config-format.md
```

## フォーマット

```json
{
  "configs": [
    {
      "itemname": "installment_count",
      "value": 60,
      "description": "分割回数"
    },
    {
      "itemname": "default_end_date",
      "value": "9999/12/31",
      "description": "終了日のデフォルト値、この日付の場合は画面上は空で表示する"
    }
  ]
}
```
