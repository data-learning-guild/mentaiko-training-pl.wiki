# About
- ユーザ検索プロジェクトにおける学習サーバーAPIの設計memo
- 一旦、メソットだけ用意して、中身の処理はダミーで実装

# リソース
- /training
    - 学習実行する場所
- /trained-models
    - 学習済モデルがある場所
    - 子リソース
        - model id
        - e.g. /trained-models/1


# メソッド（要修正）
## /training
- POST
    - 学習実行のメソッド
    - 学習を実行し、学習済みモデルを所定のパスへ保存
### パラメータ

```json
{
    "title": "Mentaiko training method",
    "type": "object",
    "properties": {
        "start_date": {
            "type": "string"
        },
        "end_date": {
            "type": "string"
        },
    },
    "required": ["start_date", "start_date"]
}
```


## /trained-models
- GET
    - 学習済みモデルの一覧を取得
### 返り値

```json
{
    "title": "Mentaiko trained model list",
    "type": "object",
    "properties": {
        "models_list" : [
            {
                "id" : {
                    "type" : int,
                },
                "start_date" : {
                    "type" : string,
                },
                "end_date" : {
                    type: string,
                },
            }
        ]
    },
}
```



## /trained-models/id
- GET
    - 学習済みモデルの取得

### 返り値
- GCSのパスを返す？

# 参考URL
## RESTful API
- https://qiita.com/NagaokaKenichi/items/ef23ca15ba0e9e5ee022
- https://munchkins-diary.hatenablog.com/entry/2019/11/14/151109
- https://qiita.com/masako5121/items/da313f407eefa9b504e6#http%E3%83%A1%E3%82%BD%E3%83%83%E3%83%89%E3%81%AE%E7%A8%AE%E9%A1%9E
## GAE
- https://cloud.google.com/appengine/docs/standard/python3/quickstart?hl=ja
- https://www.simonsnote.com/entry/flask-gae
- https://qiita.com/kai_kou/items/775bcc058aaabbdff4e7


---


# Comment

リソースの設計→各リソースにおけるメソッドの設計という流れだと考えやすい気がしました！

リソースは、「何かがある場所」or「何かをする場所」と考えられると思うので、今回なら

## ■リソース一覧

- 学習実行する場所（~/training）
- 学習済モデルがある場所（~/trained-models）

とかな気がします。
そして、それぞれであるべき機能をブレークダウンして考えると

## ■各リソースにおけるメソッド一覧

- 学習実行する場所（~/training）
    - 学習の実行メソッド
        - POST
        - パラメータ：学習実行ごとに設定したい値
- 学習済モデルがある場所（~/trained-models）
    - 学習済モデルの取得メソッド
        - GET
        - パラメータ：学習済モデルを特定する値
    - 学習済モデル一覧の取得メソッド
        - GET
        - パラメータ：特になさそう

とかでしょうか。

## HTTPリクエストパラメータの設計ポイント


このパラメータは、「HTTP呼び出し時に制御したいもの」であるべきなので、
もっと低レイヤーな情報（？）例えば、「ログファイルパス」「データ取得期間」は、（少なくとも今回は）アプリケーションの仕様レベルで決まっているものかと思いますので、HTTPパラメータにはふさわしくない気がしました。

じゃあ具体的に今回ふさわしいものはなにかと言えば、学習実行時のハイパーパラメータとかかなと思います。


私もAPIサーバー構築経験ないので、これまでのソフトウェア開発経験に基づく一意見程度に考えていただければとおもいますー！😇