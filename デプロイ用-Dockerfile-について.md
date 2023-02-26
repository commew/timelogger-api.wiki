## 参考にしたページ

Cloud Run 公式: https://cloud.google.com/ruby/rails/run?hl=ja  
上記で共有されている git リポジトリ: https://github.com/GoogleCloudPlatform/ruby-docs-samples/blob/5a0fce7f41412b0b3b208f9d3b51fdf7ad6bf1f2/run/rails/Dockerfile

## デプロイ用の Dockerfile のテスト

Dockerfile がちゃんと Rails サーバーを立てることに成功しているか、ローカルで確認する手順。

```
## ビルド
docker build -t test/dev --build-arg ENV="development" .
## 実行
docker run --rm -p 8080:8080 test/dev:latest
```

実行後に http://localhost:8080 にアクセスして、  
`ActiveRecord::DatabaseConnectionError`  
が出ていたら Rails が正常動作している。  
(docker compose ではないため、DB が見つからない)

## 本番のためのビルド

config/environments の中に定義している環境が、ビルド時に指定できる環境。  
github-actions でビルドする際のコマンドは少し変わる可能性あり。
```
# 本番
docker build -t ${IMAGE_NAME} --build-arg ENV="production" .
```
