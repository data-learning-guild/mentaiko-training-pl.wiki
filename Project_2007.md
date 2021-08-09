# APIサーバー構築

<div class="card">
    <div class="card-body">

## 目次
        
@[toc]
    </div>
</div>


Contents
=========

| Page Tree |
| --------- |
| $lsx(/Projects/API-construction) |


## プロジェクトの進め方（2020/07現在）

1. 必要な要素技術について各自調べる
2. 調べた内容を元に勉強会を開く（担当者名 ※敬称略）
    1.API （Komiya） ※7/20週あたり
    2.Slashコマンド （Miyaji） ※8/3週あたり
    3.未定
4. 土台のソースコードを（モブで）実装する
5. 詳細な部分を担当に別れて実装していく
6. 詳細な実装で得た知見を元に勉強会を開く

<div class="card border-info mb-3" style="max-width: 100%;">
  <div class="card-header">関連リンク</div>
    <div class="card-body text-info">
        <li><a href="https://scrapbox.io/dl-guild/%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E6%A4%9C%E7%B4%A2%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88">ユーザー検索プロジェクト（ScrapBox）</a></li>
        <li><a href="https://scrapbox.io/dl-guild/%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E6%A4%9C%E7%B4%A2%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88_%E3%82%81%E3%82%93%E3%81%9F%E3%81%84%E3%81%93_API%E6%A7%8B%E7%AF%89_%E8%87%AA%E7%94%B1%E5%B8%B3">ユーザー検索プロジェクト_めんたいこ_API構築_自由帳（ScrapBox）</a></li>
        <li><a href="https://trello.com/b/04sRHWFB/api%E3%82%B5%E3%83%BC%E3%83%90%E3%83%BC%E6%A7%8B%E7%AF%89">Trelloタスクボード</a></li>
    </div>
</div>

    
## 学んだことのまとめ

### 要素技術全体

- (Miyaji)簡単に[全体の流れと必要そうな知識](https://docs.google.com/presentation/d/1oRL82JBF_Mw-MYooKB0iBS75Okn3HKpDt-xdT21fJEU/edit#slide=id.g8a2d0b2445_0_0)をまとめてみました
- （masso）システムの基盤をスケルトンコードで作る方法を学ぶ手順をまとめました
    - [/user/sota_masuda/api-tech-research]

### API

- (Maho) APIとは
    - (参考) https://www.geolocation.co.jp/learn/ind/08.html
- APIリクエストとレスポンス
    - (参考) https://www.apibank.jp/contents/howto-use/use_how-api/
- APIサーバー
    - (参考)APIの仕組みが分かる・使いこなせる人材になれる記事（Pythonコード付き）
        - https://qiita.com/Saku731/items/6ae290f72e98723f165d?
- REST
    - (参考) https://qiita.com/masato44gm/items/dffb8281536ad321fb08
- PythonでREST API開発
    - Flask：Pythonの軽量なWebアプリケーション開発フレームワーク
    - FlaskでREST API開発
        - https://auth0.com/blog/jp-developing-restful-apis-with-python-and-flask/
        - https://qiita.com/trustbank_kei/items/c72c57b54332431c67ec
            - **留意点** : 上記記事のように、APIを置くならWebサーバーを立ち上げる必要がある
            - GCE上にWebサーバー構築？CloudEndpoint等を利用してサーバーレスに構築？（GCP関連詳細は下記）

### Slash command (Slack)

- (参考)Slack App開発ガイド https://booth.pm/ja/items/1475515
- Bolt 入門ガイド https://slack.dev/bolt-js/ja-jp/tutorial/getting-started
    - このガイドでは、Bolt を使用して Slack アプリを起動し実行する方法について説明します。
    - その過程で、新しい Slack アプリを作成し、ローカル環境を設定し、
    - Slack ワークスペースからのメッセージをリスニングして応答するアプリを開発します。
    - Node.js向けらしい。
- (参考)Slashコマンドでトリガーを引きCloudFunctions経由でGoogle Knoledge Graph APIを呼び出す方法
    - https://cloud.google.com/functions/docs/tutorials/slack?hl=ja#functions-prepare-environment-python

### GCP

- GCPサービス一覧・3行解説　https://cloud-textbook.com/37/
  - Cloud Functions
      - サーバレスでのプログラム実行。
      - Compute Engine や App Engine を用意する必要がない。 
      - 正式な対応言語は Node.js・Python3・Go。HTTP や、Cloud Storage・Cloud Pub/Sub をトリガーとして起動させることができる。
  - Cloud Run
      - 最近でたCloud Functionsの類似サービス。
      - HTTPトリガーに特化しているが、違いはちゃんと理解するのは難しそう。
      - [フォローチャート](https://qiita.com/okazu_dm/items/359618d01b12e23294f0)はわかりやすい
  - Compute Engine (GCE)
      - 仮想マシン (IaaS)。
      - Linux や Windows サーバを立ち上げることができる。
      - CPU のコア数やメモリを調整することも可能 (カスタムマシンタイプ)。 
      - 「プリエンプティブVM」という最大80%引きの VM もある。
      - 代償は、常に使えるとは限らない、突然落ちるかもしれない、SLA なし、24 時間経過すると必ず終了。 GCE に接続可能なディスクとして 永続ディスク がある。
      - GCE(いわゆるサーバー/インスタンス)はそのスペック次第。常時稼働で月X千円とか。停止や削除すれば発生しない。
  - App Engine (GAE)
      - GCP における PaaS サービス。
      - アプリをデプロイするだけで、インフラは GCP におまかせ。 
      - 環境構築が不要なので、オートスケールも簡単。 [【参考】](https://cloud.google.com/appengine?hl=ja)
  - CloudFunction or App Engineの選択肢が検討必要。
      - [Cloud Endpointは認証管理等に活用する](https://apps-gcp.com/cloud-endpoints-getting-started/)
  - Apigee
      - [Cloud Endpointと同様にAPIを管理するためのサービス](https://apps-gcp.com/apigee-overview/)
- アカウント発行/管理
    - サービスアカウントの仕組みと権限のスコープを確認する
        - https://www.magellanic-clouds.com/blocks/guide/create-gcp-service-account-key/
    - サービスアカウントがIDとKEY(JSONファイルその他形式)でファイルが発行されるので、それをローカルPCでもサーバーで利用すれば、BigQueryのAPIなどが叩けるようになる。OwnerやCreatorなど色々なロールが別れているので、それ毎に何ができるか確認する必要がある
- BigQueryへ投げるクエリ
    - [PythonでBiguqueryへクエリを投げる方法](https://googleapis.dev/python/bigquery/latest/index.html)
    - 主にはクエリ実行時とデータ保存容量。クエリ実行前にGUI上やDRY RUNコマンドで見積もることができる
- [GCPを使ってサーバレスでSlackの統計データを取れるようにした話](https://mahito.hatenablog.com/entry/2018/12/17/003333)
- [GCPサーバーレスなサービスまとめ](https://cloud.google.com/serverless-options?hl=ja)
    - API開発の場合、比較的単純な機能であればCloudFunction、複雑な機能の場合はAppEngineがいいらしい
- AWSサーバー レスなサービスまとめ
    - AWSではかなりシンプルな構造のサーバーレスREST APIを構築できる。GCPでも同じようにできると思うが、どんぴしゃ情報にはまだ当たれず [参考](https://dev.classmethod.jp/articles/lean-serverless-architecture-pettern/#toc-5)
    - AWS API Gateway
        - REST APIの各メソッド（GET/POST等）を管理できる。GCPでのCloud Endpoint（若干機能がずれている印象）
    - AWS Lambda
        - サーバーレスで各種プログラミング言語でのスクリプトを実行。GCPでのCloudfunction（こちらはほぼ同機能の印象）
    - AWS DynamoDB
        - サーバーレスでNoSQL DBを構築できる。今回はBigQueryまたは今後構築されるデータマートを見に行く（はず）
- [BCP-AWS比較](https://www.apps-gcp.com/gcp-aws-service-correspondence-comparison-2019-02/)
- GCP動画教材(komiya)
    - coursera
        - https://www.coursera.org/learn/gcp-fundamentals-jp
        - https://www.coursera.org/learn/gcp-infrastructure-foundation-jp
        - https://www.coursera.org/learn/gcp-infrastructure-core-services-jp/reviews
        - https://www.coursera.org/specializations/gcp-architecture-jp
    - Cloud OnAir
        - https://inthecloud.withgoogle.com/jp-onair-19/archive.html



### NLP (自然言語処理)

- (K) [NLP用Docker image](https://github.com/hoto17296/docker-japanese-nlp)
- (masso)Slack分析記事
    - [【自然言語処理】Slackコミュニティで今週盛り上がった話題を可視化してみた | Qiita](https://qiita.com/masso/items/41630aa02f1fd6cfa0a4)
    - [【自然言語処理】Slackコミュニティにおける各メンバーの発言を可視化してみた | Qiita](https://qiita.com/masso/items/dca470fbc172daeb7dfd)
- (参考)機械学習 〜 テキスト特徴量（CountVectorizer, TfidfVectorizer）
    - https://qiita.com/fujin/items/b1a7152c2ec2b4963160
- テキストデータはそのまま特徴量としては使えないため、テキストに出現する単語情報を数値に変換するプロセスを行います。
    - **CountVectorizer**
        - 出現する単語のカウントを特徴量にする手法になります。出現した単語を純粋にカウントします。
    - **TfidfVectorizer**
        - TF-IDF(索引語頻度逆文書頻度)という手法になります。
        - これは、TF（単語の出現頻度）とIDF（単語のレア度）とを掛け合わせたものになります。
    - **Word2vec**
        - 大量のテキストデータを解析し、各単語の意味をベクトル表現化する手法です。
        - 単語をベクトル化することで、単語同士の意味の近さを計算、単語同士の意味を足したり引いたりということが可能になります。https://qiita.com/g-k/items/69afa87c73654af49d36
    - **Doc2vec**
        - Word2Vecを単語レベルではなく、文や文書といった任意の長さを扱えるように拡張。
        - 任意の長さの文書をベクトル化する技術で、文やテキストに対して分散表現（Document Embeddings）を獲得することができる。https://www.google.com/amp/s/deepage.net/amp/machine_learning/2017/01/08/doc2vec
- 15stepで踏破 自然言語処理アプリケーション開発 (参考)
    - **前処理**: https://qiita.com/Hironsan/items/2466fe0f344115aff177
        - テキストのクリーニング
            - JavaScriptのコードやHTMLタグ、URL、記号の除去
    - **わかち書き、形態素解析**
        - 形態素解析とは入力されたコーパスを「名詞」，「動詞」のように品詞レベルに分類すること。word2vecやトピックモデルなど，自然言語処理において分かち書きは必須
            - **Mecab**: 形態素解析してくれるエンジン。https://qiita.com/shutokawabata0723/items/eb72a47f6543efe2b951
    - **分かち書きした単語に対してテキストの正規化**
        - 文字種の統一
            - 文字種の統一ではアルファベットの大文字を小文字に変換する、半角文字を全角文字に変換するといった処理を行います。
        - 数字の置き換え
            - 「2017年1月1日」のような数字が含まれる文字列が出現したとしましょう。
            - 数字の置き換えではこの文字列中の数字を「0年0月0日」のように変換してしまいます。
            - 数字の置き換えを行う理由は、数値表現が多様で出現頻度が高い割には自然言語処理のタスクに役に立たないことが多いからです。
    - **特徴抽出**: https://qiita.com/kazukiii/items/d717add45bbc76a71430
        - **Bag of Words**
            - テキスト文書を単語の出現回数のベクトルで表現したもの。
            - テキストデータセット中に現れる全ての単語を集めたものを語彙(vocabulary)と呼びます。
            - BoWベクトルは、語彙中の全ての単語に対して、テキスト中にその単語が出現した回数を並べたものです。
            - デメリットとして、Bag-of-Wordsでは単語の順序は保持されず、テキスト中に単語が何回現れたかだけを記憶します。
            - しかし、文章を単語に分解することで失われる情報があります。
            - 例えば、'not bad' は 'good' と意味としては同じですが、'not' と 'bad' に分解されることでその意味は失われてしまいます。
        - **TF-IDF**
            - 特徴量スケーリングの一つの方法です。
            - TF-IDFはTFとIDFの積になります。TFは単語の出現頻度（Term Frequency）、IDFは逆文書頻度（Inverse Document Frequency）を意味しています。
        - **okapi BM25**
            - Okapi BM25はTF-IDFと同様に文書内に出現する単語についてその単語の重要度を算出する手法であり，一般的にTF-IDFより良い結果が得られるとされている．
            - TF-IDFで使用した２つの情報(TF値，IDF値)に加え，文書に含まれる総単語数に関する情報（DL値）を用いる。https://mieruca-ai.com/ai/tf-idf_okapi-bm25/
    - **識別器**
- (参考) [自然言語処理エンジニアを目指したい方が読むと良いオススメの書籍５選](https://note.com/kazu_t/n/n5a1cf27fe058)
    - Lv1 15stepで踏破 自然言語処理アプリケーション開発 
    - Lv2 自然言語処理
    - Lv2-3 ゼロから作るDeep Learning❷
    - Lv4 深層学習による自然言語処理
- （参考）ご存知の方も多いかと思いますが、@youwhtさんおQiita記事は扱うネタが面白く、楽しみながら自然言語処理の流れがつかめて良いかもしれない
    - [平成の次の元号を、AIだけで決めさせる物語](https://qiita.com/youwht/items/0b204c3575c94fc786b8)
    - [「赤の他人」の対義語は「白い恋人」 これを自動生成したい物語](https://qiita.com/youwht/items/f21325ff62603e8664e6)
    - [AIが三国志を読んだら、孔明が知力100、関羽が武力99、を求められるのか？をガチで考える物語](https://qiita.com/youwht/items/92056e63498c36de4e3b)
- 質問応答技術 (K)
    - 今回実装したい技術は、「slackに投げられた質問から、『知りたがっていること』を抽出し、そのことについて知っている確率が高い人をpick outする」ことと勝手に解釈しています。すると、単語のベクタライズ等基本的な技術の先には、質問応答技術があるべきかな、と
    - [わかりやすい資料（「質問応答システム入門」](https://www.slideshare.net/torotoki/ss-14069592) ちょっと古い、、
    - 必要なのは質問解析（固有表現の抽出）??詳しいかどうか（知っている人の抽出）はTF-IDF等により実装可能（ただし質問である場合や、「ﾁｮﾒﾁｮﾒって初めて聞いた」などといった文脈の場合には「知らない」に分類されるべき？確率として広く捉えれば問題なし？むしろその単語を聞いたことがある民、というように解釈するべき？）？
    - [質問応答システム (自然言語処理シリーズ2)2009年出版なので情報が古いかも（Amazon)](https://www.amazon.co.jp/dp/4339027529/ref=cm_sw_em_r_mt_dp_U_VDUbFb1F3WVPK)
    - Cabochaなどの係り受け分析も有効か [参考Qiita記事](https://qiita.com/nezuq/items/f481f07fc0576b38e81d)

[**追加調査**](https://dlg-masso.growi.cloud/user/KJMAN678/%E3%83%A1%E3%83%A2/2020/07/14/nlp)

### 開発ノウハウ

- モブプロ ベストプラクティス(komiya)
    - https://aloerina01.github.io/blog/2019-03-12-1
    - https://note.com/erukiti/n/nd14df57c4312
- ツール
    - [VSCode Live Shareすげぇ](https://qiita.com/taichi0514/items/95aca7428376a7b41f90)
