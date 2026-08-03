# 画面一覧を記載するファイルです

システムで利用する画面一覧を定義する
る
screenTypeの種類は以下とする
normal: 通常の画面遷移をする画面
mordal: モーダル画面
modless: モードレス画面（基本的には利用しない）

## ファイルの格納先

```text
プロジェクトフォルダ
└ screen-list-format.md
```

## フォーマット

```json
{
  "screens": [
    {
      "screenId": "login",
      "screenName": "ログイン画面",
      "screenType": "normal",
      "fileName": "login.json",
      "description": "ログイン画面"
    },
    {
      "screenId": "dashbord",
      "screenName": "ダッシュボード画面",
      "screenType": "normal",
      "fileName": "dashbord.json",
      "description": "ダッシュボード画面"
    }
  ]
}
```
