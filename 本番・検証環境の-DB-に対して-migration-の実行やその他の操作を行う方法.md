## 実行方法

ローカル開発環境の docker compose を立ち上げて、`docker compose exec api bash` でコンテナに入り、  
以下のコマンドを実行することでそれぞれの環境の DB への操作を行うことができる。  
(以下の `production` と記載している部分を `staging` に変更することで検証環境の操作ができる)

## migration

```
## migration 実行、状態の確認
bin/rails db:migrate RAILS_ENV=production
bin/rails db:migrate:status RAILS_ENV=production

## rollback (drop database; は PlanetScale ではできないので、rollback を n 回繰り返す)
bin/rails db:rollback STEP=10 RAILS_ENV=production
```

## DB を操作したい場合

以下のコマンドを実行すると MySQL CLI が起動しパスワードの入力が求められる。  
共有ドライブで管理している DB 接続情報のパスワードを使うことでアクセスができる。
```
bin/rails dbconsole --environment=production
```
