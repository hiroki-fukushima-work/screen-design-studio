# 画面詳細を記載するファイルです

画面の詳細を定義する

画面の要素はオブジェクトとコントロールの入れ子構造で表現する

## データ型

データ型には以下の種類を利用する

### オブジェクト型

子要素を許容する

- table:テーブル型
  子要素にはプリミティブ型しか配置できない
  列ごとにソートの有無、検索対象の指定が行える
  "sortable": true,
  "filterable": true
  検索項目がある場合、リストの上部に検索用のコントロールを自動的に追加する

- tab:タブ型
  　タブ切り替えで表示非表示を変更出来る型

- tab:タブ型
  　タブ切り替えで表示非表示を変更出来る型

- group:グループ型
  　単純にオブジェクトをグループ枠で囲う

- accordion:アコーディオン型

  見出し項目と詳細項目を定義します。

  初期状態では見出し項目のみ表示されます。
  利用者が見出し部分を選択すると詳細項目が表示されます。
  再度選択すると詳細項目は非表示になります。

  複数のアコーディオンをリスト形式で表示することが可能です。
  大量の情報を省スペースで表示する場合に利用します。
  ``

- radioGroup:ラジオボタングループ
  ラジオボタンをグルーピングする際に囲む、表示には影響しない

### プリミティブ型

子要素を許容しない単純データ型

- label:キャプション文字列
  　captionに表示したい文字列のメッセージ定義識別子「login.loginId」などを指定する

- string:文字列型
  minLength,maxLengthが指定されている場合UI側サーバー側のバリデーションチェックを行う
  文字種

- password:文字列型
  stringに準拠、コントロールはパスワードのマスクをする

- select:選択型
  enumから選択する場合は以下のように指定する
  "enumName": "Status"
  データベースのマスターテーブルから選択する場合は以下のように指定する
  "tableName": "通貨マスタ",
  "displayColumn": "currency_name",
  "valueColumn": "currency_id"

- date:日付指定型
  日付ピッカーを使って入力する

- time:時刻指定型
  時刻ピッカーを使って入力する

- dateTime:日付時刻指定型
  日付時刻ピッカーを使って入力する

- integer,bigint: 数値入力

- tree:ツリー編集型
  enumから選択する場合は以下のように指定する
  "enumName": "Status"
  データベースのマスターテーブルから選択する場合は以下のように指定する
  "tableName": "通貨マスタ",
  "displayColumn": "currency_name",
  "valueColumn": "currency_id"

- checkBox:チェックボックス

- radioButton:ラジオボタン

### 属性

- required 必須
- visible 表示
- hidden 非表示（キー情報などユーザーには見せないが処理場で必要になる項目）
- editable 編集化
- readOnly 読み取り専用
- enable 有効
- disable 無効（テキストボックスで、Disable状態の場合は読み取り専用にして背景色をダイアログ色で表示することで表現する）

## ファイルの格納先

```text
プロジェクトフォルダ
└ [スクリーンID].md
```

## フォーマット

```json
{
  "screenId": "login",
  "screenName": "ログイン画面",
  "items": [
    {
      "name": "ユーザーID",
      "physicalName": "UserId",
      "visible": true,
      "editable": false,
      "required": true,
      "domain": "ユーザーID",
      "caption": "ログイン"
    },
    {
      "name": "パスワード",
      "physicalName": "password",
      "visible": true,
      "editable": false,
      "required": true,
      "domain": "パスワード",
      "caption": "パスワード"
    },
    {
      "name": "ログインボタン",
      "physicalName": "LoginButton",
      "dataType": "Button",
      "visible": true,
      "caption": "ログイン",
      "description": "ログイン後はダッシュボードに遷移する"
    }
  ]
}
```

```json
{
  "screenId": "login",
  "screenName": "ログイン画面",
  "items": [
    {
      "name": "ユーザーID",
      "physicalName": "UserId",
      "visible": true,
      "editable": false,
      "required": true,
      "domain": "ユーザーID",
      "caption": "ログイン"
    },
    {
      "name": "パスワード",
      "physicalName": "password",
      "visible": true,
      "editable": false,
      "required": true,
      "domain": "パスワード",
      "caption": "パスワード"
    },
    {
      "name": "ログインボタン",
      "physicalName": "LoginButton",
      "dataType": "Button",
      "visible": true,
      "caption": "ログイン",
      "description": "ログイン後はダッシュボードに遷移する"
    }
  ]
}
```
