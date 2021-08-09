
# SIMPLIFIED PROJECT PLAN

## OBJECTIVES (目的)

- 汎用性は低くてもいいので、いくつかの単語について精度高くレコメンドする検索基盤を作ること
- 一連の周辺技術についてチームメンバーが学び、アウトプットすること（ **本ソースはOSS化する予定なので、開発での学びは個人情報のみ気遣えば外だしOK** ）


## GOAL (ゴール)

### QUALITY (品質)

- タイムアウトすることなくレスポンスを返せるシステム
- 本ギルドにおいて重要と思われる代表的なトピックについて、目標とするレコメンド性能評価基準をクリアするシステム（目標はプロジェクト中に決める予定）


### DELIVERY (完成目標期日)
2021/04/30

## SCOPE (スコープ)

### SYSTEM OVERVIEW (システム構成図)
diagram link [here](https://drive.google.com/file/d/1QPkndF17gyR8Vs3TdEExw3AuueYWecXq/view?usp=sharing)

#### NOW (現状)

- 概要
    - ①：Slash command
        - ユーザー検索コマンド（`/user_search`）
        - 機能自体は実装済み
        - ただし、コールドスタート問題があるのでレスポンス速度を早くしたい（**対象**）
    - ②：Recommender API
        - 学習内容とSlashコマンドからの入力内容を照らし合わせてユーザーをレコメンドするAPIサーバー
        - 簡単な機能は実装済み
        - API機能と推論機能が一緒になっているので、分離したい（**対象**）
    - ③：Training
        - レコメンド機能を実現するためにSlackの会話データを学習する
        - 現状は、ローカルで実行し、「訓練済みのモデルファイル」「ユーザーごとのベクトル」をCloudStorageにアップロードしている
        - 学習もサーバー上で実行できるようにしたい（**対象**）
    - ④：ETL
        - SlackAPI経由でSlackの会話データやメタデータをBigQuery上のDWHに保存する処理
        - 現状は、1台のGCEでcronタスクを立てて、日次で実行している
        - 改善したい点が3つある（**★★本プロジェクト対象外★★**）
            - CloudFunctionsでサーバーレス化する
            - Transformを改修し、より使いやすく、漏れのないDWHにしたい。（データモデリングの改修、DataLakeの追加など）
            - Embulk, Digdagを導入し、高速バルクインポート＋ワークフローの管理を実現したい

![da77ba120cc806172e7683539713c7d1](https://user-images.githubusercontent.com/47057787/128658123-3d66015a-fdb3-462c-b545-f620e70ef88d.png)


#### Phase 1 : THIS PROJECT'S GOAL (本プロジェクトのゴール)

- Slash command のレスポンス速度改善
- Trainingマシンのサーバー化
- ReccomenderAPIサーバーとInferenceサーバーの分離（大変そうなのでスコープから外すかも）

![7e67b6690c3de45403f4d9be5e081c80 (1)](https://user-images.githubusercontent.com/47057787/128658130-6c5cd097-07db-4002-9996-f7a333e4ca09.png)

#### Phase 2 : NEXT PROJECT (もっと先のゴール)

- ETL改善

![e5f67f0835f7fc211920bb635ee35667](https://user-images.githubusercontent.com/47057787/128658148-0da7f961-7340-41cc-8e98-f2a956c523a8.png)

### DELIVERABLES (成果物)

- Slash command
- Recommender API server
- Inference server
- Training serever


## TIME FRAME (タイムスケジュール・スプリント)

- KICK OFF : 03/01 week
- SPRINT 1 : 2021/03/01 - 2021/03/14
- SPRINT 2 : 2021/03/15 - 2021/03/28
- SPRINT 3 : 2021/03/29 - 2021/04/11
- SPRINT 4 : 2021/04/12 - 2021/04/25


## PROJECT STRUCTURE (体制)

`※2021/03/04現在`

- Project manager: masso
- Developers
    - けいすけさん
    - ライトさん
    - Yoshiokaさん
    - masso

## 開発リポジトリ
- [まとめ](https://data-learning-guild.slack.com/archives/C01RVFRRCEL/p1620562226013100)


## TASK CONTROLL （タスク管理）

- GitHub Project Boards ([here](https://github.com/orgs/data-learning-guild/projects/2))

- **選定理由**
    - 今回はGitHub上での開発がメインである、かつ
    - GitHubレポジトリと紐づく為、タスクとISSUEの二重管理をせずに済む


## COMMUNICATION (コミュニケーションルール)

```
※Slack上に開発メンバー用のプライベートチャンネルを作る予定
※コミュニケーションはテキストチャットでもビデオチャットでも良い。適宜判断する。
```

- Daily Scrum
    - 日次でその日の進捗をSlackでラフに共有
        - SlackBotに毎日スレッドを立ててもらう
- 雑相（雑談・相談）
    - 「わからないこと、詰まってること」の相談。「やったーできたー」などの朗報などなんでも
    - Slackでのテキストコミュニケーションでも良いし、ビデオチャットでも良い
    - Zoomが使いたい場合は、massoに連絡をおねがいします（部屋用意します）
- Sprint Planning
    - Sprint開始時にGitHubのプロジェクトボードを更新
    - 当該スプリントで完了させるバックログアイテムの選出とその担当者を入力
        - massoが入力の責任を負う、メンバーからの提案（これやりたい・あれやりたい）ウェルカム
- Sprint Review/Retrospective
    - Sprint終了時に実施（極力ビデオチャットで30分〜1時間）
    - 当該スプリントで完了したバックログのレビューやプロジェクトの進め方・計画の見直しなど



## RISK AND MEASURES (リスクと対策)

| No. | Risk | Measure |
| --- | ---- | ------- |
| 1 | クリティカルパス中の作業担当者が作業時間をとれなくなり、全体が遅れる | ・基本的にモジュールの担当は複数人体制にする<br>・小さく始める。複数モジュールを同時に作らないようにする。 |
| 2 | Slack, GCPのアクセストークンなどが外部に漏洩する | ・トークンファイルはソースとは別のディレクトリに保存<br>・当該ファイルパスを環境変数に設定する<br>という構成で統一する<br>その他の人的ミスで漏れた場合は、トークンを再生成 |

