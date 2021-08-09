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