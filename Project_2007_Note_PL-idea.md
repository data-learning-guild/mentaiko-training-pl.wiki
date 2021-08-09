# digdag, embulkの環境をGoogleCloudで構築

### やったこと

1. DigdagとEmbulkのDocker化
    - 一つのDockerFile/サーバーでDigdagとEmbulkを構築
    - ソースコードをGithubへアップロード
        -  https://github.com/herobushi/digdag_embulk/blob/master/Dockerfile
    - Dockerイメージ化してDocker Hubへアップロード
        - https://hub.docker.com/repository/docker/herobushi/digdag_embulk

1. GoogleComputeEngine上にDigdag-Embulkサーバーを構築
    - Dockerイメージを個人GCPプロジェクトのGoogleContainerResitryへアップロード
        - https://cloud.google.com/container-registry/docs/quickstart?hl=ja
            -  Pushするイメージ名に注意
    - GCRへアップロードしたイメージからGoogleComputeEngineのサーバーを構築
    - 外部IPアドレス取得にチェックをいれる
    - 上記外部アドレスへアクセスするとDigdagサーバーへアクセス\

#### 手順
   https://docs.google.com/document/d/1cg6j9TywMJm86Netg1TrARpcwEEDRy_WnL-tdbzyaZE/edit?usp=sharing

#### ★問題★
- 誰でもIPを知っていたらDigdagサーバーへアクセスし処理を走らせてしまう。。


### 止まっていること

#### (課題)GCEサーバーへギルド内メンバーのみ限定アクセスできるようにする
- (パターン1)踏み台サーバーを別でGCEで立て、ポートフォーファワードでDiddagサーバーへアクセスするようにする
    - https://medium.com/google-cloud-jp/gcp%E3%81%AB%E3%82%BB%E3%82%AD%E3%83%A5%E3%82%A2%E3%81%AA%E8%B8%8F%E3%81%BF%E5%8F%B0%E3%82%B5%E3%83%BC%E3%83%90%E3%83%BC%E3%82%92%E4%BD%9C%E6%88%90%E3%81%99%E3%82%8B-9bbbed44fe3a
    - https://blog.jicoman.info/2018/09/build-bastion-instance-on-gcp/
    - ★踏み台サーバーから本丸DiddagサーバーへSSHアクセスできない。。GCEサーバー間の疎通ってどうやる？ 
   
- (パターン2)GCP Identity-Aware Proxy (IAP)を使って、Gmailログインをかます(登録したGoogleアカウントのみ許可)    
     - https://qiita.com/mksamba/items/21ce9c4f97d9ae04a82a
     - https://www.apps-gcp.com/gcp%E3%81%A7%E7%84%A1%E6%96%99https%E5%8C%96%EF%BD%9Bcompute-engine%E7%B7%A8%EF%BD%9D/#DNSDNS
         - ★ IAPはHTTPS、ロードバランサーが必須仕様のよう。
         - GCEテンプレート作成 (通常GCE構築を型化する)
         - インスタンスグループ作成 (テンプレートから複数GCE立てる感じで冗長化。LBへの紐付け用)
         - freenomサイトで無料ドメイン
         - CloudDNSを設定 (Aレコード追加)
         - ファイヤーウォール設定 (Health checkを通す設定で一時つまった)
         - ロードバランサーを作成して上記諸々紐付けを作成
         - ★ マネージドSSL証明をGCP内にて取得するも、アクティブ化せず。。解決せず。。
             - SSL証明書取れたら簡単にいける？？ https://qiita.com/mksamba/items/21ce9c4f97d9ae04a82a
     - そもそもの課題として、DigdagサーバーにはWebサーバー機能以外の処理機能もデフォルトだと同梱されているので、複数インスタンス立ててしまって大丈夫なのか？？（1インスタンスのみでインスタンスグループを設定すればよい？）
         - HA構成にする方法→ 
             - https://techblog.zozo.com/entry/digdag_ha
             - https://qiita.com/pilot/items/69cbae56d85a443fb623

- (パターン3) Digdagのログイン機能をつかう？
    - https://twitter.com/frsyuki/status/878064233589522433 しか情報がない。。

- (パターン4) 前段にサーバーを立ててBasic認証？(低セキュア)



### MTG議事録
https://scrapbox.io/dl-guild/%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E6%A4%9C%E7%B4%A2%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88_%E3%83%91%E3%82%A4%E3%83%97%E3%83%A9%E3%82%A4%E3%83%B3MTG_2020%2F08%2F10







