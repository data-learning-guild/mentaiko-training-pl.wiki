# 学習サーバーを構築する上でのnote
## 基本構成
- 我々の要求を満たすには、[バッチ学習パターン](https://mercari.github.io/ml-system-design-pattern/Training-patterns/Batch-training-pattern/design_ja.html)が良さそう
    - Job management serverとJob serverを切り分ける
    - 分散処理とか冗長化サーバーみたいに、管理 vs 管理されるもの×Nという体制が基本っぽい

### Job mng serverの役割スコープ
- 定期実行（Cloud Scheduler）
- データ取得パラメータ提供
- データ取得期間
- 学習データ保存先パス（オプション）
- モデル保存先パス（オプション）
### 学習サーバーの役割スコープ
- 既存機能を経過ごとに中間ファイルをはきながらすべて担当
    - [既存機能まとめ](https://github.com/data-learning-guild/mentaiko-word-embedding/blob/main/doc/api_design.md)

### フォルダ構成
- jobごとに、フォルダ管理
    - データ
        - 生データ
        - メタデータ
        - 学習データ
        - テストデータ
    - モデル
        - 学習済みモデルファイル
    - ログ
        - 実行ログ
        - 評価結果データ

参考：https://towardsdatascience.com/mlops-practices-for-data-scientists-dbb01be45dd8


## 進め方案
1. Phase1：データの流れを作り切る
    1. APIサーバー（データ取得/前処理/学習/vectorizeはダミー）
        - GCSにダミーのモデルとベクタをアップロード
    1. CloudSchedulerからAPI処理たたく
1. Phase2：既存ロジックを実装する
    1. APIサーバー（学習/vectorizeはダミー）
        - BQからデータ取得
        - Slack talk の整形
        - 学習用データの作成
        - Doc2Vecモデル学習
        - 各ユーザーのベクタライズ
1. Phase3：アウトプットファイルの整備
    1. 既存機能に従って、生成された学習済みモデルをGCSへアップロード
    2. 各種ログファイルの管理を整備
        -  併せて、GCSへアップロード
1. 次プロジェクト：レコメンドアルゴリズムの改良
    - 今回は既存レコメンドアルゴリズムには手をつけない
### Phase1実施詳細
1.  CloudScheduler＋CloudFunctions+StackDriverLoggingを使って、Job mng serverを構築する
1.  学習serverの実施予定処理ごとに、関数を作成
    - dummy in/dummy outとする
    - 関数分割は、[既存機能](https://github.com/data-learning-guild/mentaiko-word-embedding/blob/main/doc/api_design.md#%E6%97%A2%E5%AD%98%E6%A9%9F%E8%83%BD%E4%B8%80%E8%A6%A7)を基準に構成
1.  Job mng serverから学習serverAPIをたたいて、dummy dataを受け取る

#### [作業分担案]
- Job mng server構築：１名→massoさん
    - CloudScheduler等の使い方を調べて、APIを定期実行できるようにする
    - APIの処理結果に基づいて、エラー処理・通知等も簡単に実装する
- Dummy learning server構築：１名→Yoshioka
    - flaskAPIを実装して、GAE上にデプロイする
    - dummy in/outの関数を既存機能ごとに開発する

### Phase2実施詳細
1. Phase1で作成した関数について、各処理を実装していく
    - 各種アウトプットファイルは、一旦学習サーバーのローカルで保存
### Phase3実施詳細
1. Phase2でローカル保存していたファイルをGCSへアップロードする処理を実装
2. 中間データやログファイルも併せてアップロードする
    - ファイル構成等も検討

## パイプラインに必要な要素と実現するために使うサービス
- ジョブ管理サーバー：CloudScheduler＋CloudFunctions+StackDriverLogging
    - [CoudTasks](https://cloud.google.com/tasks?hl=ja)のほうがもしかして向いている？
- ジョブ実行マシン（DWHからデータ収集）
- ジョブ実行マシン（データの前処理）
- ジョブ実行マシン（学習）
- ジョブ実行マシン（評価）
- ジョブ実行マシン（モデル及び推論器のビルド）
- ジョブ実行マシン（モデル、推論器、評価の記録）
- In 元データ：BigQuery
- Out モデルリポジトリ：CloudStorage
- Out 推論用ナレッジベース（ユーザーベクター）：Something like RDB
- Out 評価結果保存場所：（保留、そもそもレコメンドの評価の仕組みがない）

## 構成案図

![b059df71625f3292c2acb7996644502d](https://user-images.githubusercontent.com/47057787/128658269-141ea8ca-11ea-4921-951d-c04062cf4dcc.png)

### 詳細 - Training Component

大きく４つのプログラムを作ることになりそう。（簡単のためリポジトリは分けない想定）

![fd8f3253e1eaf12947914c0164e51e60](https://user-images.githubusercontent.com/47057787/128658304-5e6b25ef-e20b-4b89-b048-934e8f5c5c29.png)

# 参考資料
■参考資料
- [メルカリ機械学習デザインパターン at GitHub](https://github.com/mercari/ml-system-design-pattern)
- [メルカリ機械学習デザインパターン at GitHub Pages](https://mercari.github.io/ml-system-design-pattern/README_ja.html)
- [Cloud scheduler](https://www.apps-gcp.com/cloud-scheduler-managed-job-engines/)
    - [Cloud scheduler Quick start](https://cloud.google.com/scheduler/docs/quickstart)
- [RESTfulパターン](https://ai-can-fly.hateblo.jp/entry/flask-directory-structure)