## デプロイが必要なサービス

- Artifact Registry
- Cloud Run

## github actions にてデプロイテストを繰り返す際の注意点

### Artifact Registry

Artifact Registry はイメージのサイズによって料金がかかるため、Artifact Registry にプッシュするのを試す際には、  
最小サイズのコンテナイメージをビルドしてプッシュするテストを行うのがよい。  
Dockerfile の記述を以下のようにすればとても小さいイメージをビルドできる。  
(これより小さいものもあるかも、私が知ってる最小)
```
FROM scratch
```

github actions による Artifact Registry へのプッシュが成功したら、Cloud Run のデプロイだけを job で行うようにして、  
Cloud Run デプロイのテスト中は無駄にイメージをプッシュしないように注意する。

### Cloud Run

Cloud Run デプロイのテストをする際には、デフォルトでは port 8080 をリッスンしていないコンテナイメージだとデプロイに失敗するので、  
Cloud Run のサービスにて「新しいリビジョンの編集とデプロイ」から、「コンテナポート」を 80 に変更する。

Dockerfile の記述を以下のようにしてビルドしたイメージを Artifact Registry にプッシュしておき、  
デプロイ時にそのイメージを指定するように github actions を記述する。

```
FROM nginx:mainline-alpine-slim
EXPOSE 80
```

## 現状の進捗 (2023-03-11)

現状では github actions を使用したデプロイ自動化にて Artifact Registry へのプッシュまでは成功しているが、  
Cloud Run のデプロイにて Permissino 周りのエラーでまだ成功していない。  

試して貰える場合は、こちらの wiki を参照。
[GCP 環境構築手順 (初期段階)](https://github.com/commew/timelogger-api/wiki/GCP-%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89%E6%89%8B%E9%A0%86-(%E5%88%9D%E6%9C%9F%E6%AE%B5%E9%9A%8E))