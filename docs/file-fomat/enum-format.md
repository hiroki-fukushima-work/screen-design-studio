# ターゲットプロジェクトで利用するENUMを定義するファイルです

ここで定義したENUMの定義はConfigファイルに定義してJavaやJavaScriptで参照します

## ファイルの格納先

```text
プロジェクトフォルダ
└ enums.json
```

## フォーマット

```json
{
  "enums": [
    {
      "enumName": "Status",
      "description": "申請状態のステータスを管理する",
      "values": [
        {
          "value": "EDITING",
          "label": "編集中",
          "description": ""
        },
        {
          "value": "PENDING",
          "label": "承認待ち",
          "description": ""
        },
        {
          "value": "APPROVED",
          "label": "承認済み",
          "description": ""
        },
        {
          "value": "CANCELLED",
          "label": "キャンセル",
          "description": ""
        }
      ]
    },
    {
      "enumName": "Role",
      "description": "ロールの種類を管理する",
      "values": [
        {
          "value": "ROLE_USER",
          "label": "一般ユーザー",
          "description": "システムを利用する一般ユーザー"
        },
        {
          "value": "ROLE_FINANCE",
          "label": "財務担当者",
          "description": "総務部の担当者"
        },
        {
          "value": "ROLE_MANAGER",
          "label": "業務管理者",
          "description": "マスターメンテナンスを行う業務管理者"
        },
        {
          "value": "ROLE_VENDER",
          "label": "保守ユーザー",
          "description": "システム保守を行うベンダー作業者"
        }
      ]
    }
  ]
}
```
