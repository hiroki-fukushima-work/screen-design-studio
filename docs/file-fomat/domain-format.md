# ドメイン定義を記載するファイルです

システムで利用するドメインを定義する
このドメイン定義はOpenAPI、DB、画面項目定義、バリデーションチェックで利用する

ドメイン定義を参照する場合は"domain": "ドメイン名"で定義する
ドメインで定義されていない属性やドメインで定義されている属性を上書きすることが出来る

Enum定義を指定する項目の場合はenumNameにenumの項目名、enumFieldにvalueかnameを指定する

文字種は下記の中から複数の組み合わせを選択する、複数ある場合は "+" で繋げる

- 全ての文字列
- 数字
- 英字
- 英字大文字
- 英字小文字
- 記号
- 個別の記号 を指定する場合はダブルクォーテーションで囲んだ文字列を繋げる
  　ダブルクォーテーションを含めたい場合は"\""のようにエスケープする
  　ex） 英字+数字+".+-"

## ファイルの格納先

```text
プロジェクトフォルダ
└ domain-displayFormat.md
```

## フォーマット

```json
{
  "domains": [
    {
      "domainName": "ユーザーID",
      "domainPhysicalName": "UserId",
      "dataType": "string",
      "kind": "全ての文字列",
      "minLength": 8,
      "maxLength": 128,
      "note": "Cognitoに依存する"
    },
    {
      "domainName": "パスワード",
      "domainPhysicalName": "Password",
      "dataType": "password",
      "kind": "英数記号",
      "minLength": 8,
      "maxLength": 128,
      "note": "Cognitoに依存する"
    },
    {
      "domainName": "日付",
      "domainPhysicalName": "LocalDate",
      "dataType": "LocalDate",
      "displayFormat": "YYYY-MM-DD",
      "note": "日付"
    },
    {
      "domainName": "日時",
      "domainPhysicalName": "LocalDateTime",
      "dataType": "LocalDateTime",
      "displayFormat": "YYYY-MM-DD hh:mm:ss",
      "note": "日時"
    },
    {
      "domainName": "開始日",
      "domainPhysicalName": "StartDate",
      "domain": "日時",
      "note": ""
    },
    {
      "domainName": "金額",
      "domainPhysicalName": "Amount",
      "min": -999999999999999999,
      "max": 999999999999999999,
      "dataType": "bigint",
      "displayFormat": "#,##0",
      "note": "金額"
    },
    {
      "domainName": "数量",
      "domainPhysicalName": "Quantity",
      "dataType": "integer",
      "displayFormat": "#,##0",
      "note": "数量"
    },
    {
      "domainName": "率",
      "domainPhysicalName": "Rate",
      "dataType": "decimal",
      "displayFormat": "0.00%",
      "note": "パーセント表記の値で利用する"
    },
    {
      "domainName": "ステータスID",
      "domainPhysicalName": "StatusId",
      "dataType": "string",
      "enumName": "Status",
      "enumField": "value",
      "note": "ステータスID"
    },
    {
      "domainName": "ステータス名",
      "domainPhysicalName": "StatusName",
      "dataType": "string",
      "enumName": "Status",
      "enumField": "name",
      "note": "ステータス名"
    }
  ]
}
```
