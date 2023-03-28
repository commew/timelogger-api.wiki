## 作業概要

github actions にて自動デプロイを行う際に、Workload Identity 連携を使ってアカウント認証を行う。  
そのために Workload Identity 連携の設定を事前にしておく必要がある。

### 作業手順

1. ローカルにて gcloud-cli をインストール。  
2. `gcloud auth login` で編集権限を持ったアカウントにてログイン
3. 以下のコマンドを上から実行。

## 実行したコマンド一覧

```
### 以下のコマンドを実行した際の実行ユーザーが持っていたロール:
# 編集者
# Project IAM 管理者 (プロジェクト内の権限を付与するため)
# IAM Workload Identity プール管理者 (Workload Identity 周りの設定のため)
# サービス アカウント管理者 (サービスアカウントへの権限付与のため)

### 変数の用意

# GCP のプロジェクト ID
PROJECT_ID="timelogger-api" 
# 任意のサービスアカウント名
SERVICE_ACCOUNT_NAME="github-actions-deploy"
SERVICE_ACCOUNT_EMAIL="${SERVICE_ACCOUNT_NAME}@${PROJECT_ID}.iam.gserviceaccount.com"

# Workload Identity 関連
POOL_NAME="deploy-provider-pool"
POOL_DISPLAY_NAME="Deploy provider pool"
PROVIDER_NAME="deploy-account-provider"
PROVIDER_DISPLAY_NAME="Deploy account provider"
GIT_REPO="commew/timelogger-api"

# 変数の確認
echo $PROJECT_ID; echo $SERVICE_ACCOUNT_NAME; echo $SERVICE_ACCOUNT_EMAIL
echo $POOL_NAME; echo $POOL_DISPLAY_NAME; echo $PROVIDER_NAME; echo $PROVIDER_DISPLAY_NAME; echo $GIT_REPO


### サービスアカウントの準備

# サービスアカウントの作成
gcloud iam service-accounts create "${SERVICE_ACCOUNT_NAME}" \
--project "${PROJECT_ID}"

## プロジェクト内の権限をサービスアカウントに付与

# Cloud Run 管理者
gcloud projects add-iam-policy-binding "${PROJECT_ID}" \
  --member="serviceAccount:${SERVICE_ACCOUNT_EMAIL}" \
  --role="roles/artifactregistry.admin"

# Artifact Registry 管理者
gcloud projects add-iam-policy-binding "${PROJECT_ID}" \
  --member="serviceAccount:${SERVICE_ACCOUNT_EMAIL}" \
  --role="roles/run.admin"

# サービスアカウントユーザーロール
gcloud projects add-iam-policy-binding "${PROJECT_ID}" \
  --member="serviceAccount:${SERVICE_ACCOUNT_EMAIL}" \
  --role="roles/iam.serviceAccountUser"

# 権限の確認
gcloud projects get-iam-policy "${PROJECT_ID}"  \
  --flatten="bindings[].members" \
  --format='table(bindings.role)' \
  --filter="bindings.members:${SERVICE_ACCOUNT_EMAIL}"
# ROLE
# roles/artifactregistry.admin
# roles/iam.serviceAccountUser
# roles/run.admin


### Workload Identity 連携の準備
# 参照: https://github.com/marketplace/actions/authenticate-to-google-cloud#setting-up-workload-identity-federation

# Workload Identity プールを作成
gcloud iam workload-identity-pools create "${POOL_NAME}" \
  --project="${PROJECT_ID}" \
  --location="global" \
  --display-name="${POOL_DISPLAY_NAME}"

# Workload Identity プールの ID を取得
WORKLOAD_IDENTITY_POOL_ID=$(
  gcloud iam workload-identity-pools describe "${POOL_NAME}" \
    --project="${PROJECT_ID}" \
    --location="global" \
    --format="value(name)"
)
echo ${WORKLOAD_IDENTITY_POOL_ID}

# Workload Identity のプールに GCP の外への OpenID Connect のための Provider を作成する
gcloud iam workload-identity-pools providers create-oidc "${PROVIDER_NAME}" \
  --project="${PROJECT_ID}" \
  --location="global" \
  --workload-identity-pool="${POOL_NAME}" \
  --display-name="${PROVIDER_DISPLAY_NAME}" \
  --attribute-mapping="google.subject=assertion.sub,attribute.actor=assertion.actor,attribute.repository=assertion.repository" \
  --issuer-uri="https://token.actions.githubusercontent.com"

# github の特定のレポジトリのから呼び出される Workload Identity プロバイダに、上で作成したサービスアカウントに成りすますことを許可するロールを付与する
gcloud iam service-accounts add-iam-policy-binding "${SERVICE_ACCOUNT_EMAIL}" \
  --project="${PROJECT_ID}" \
  --role="roles/iam.workloadIdentityUser" \
  --member="principalSet://iam.googleapis.com/${WORKLOAD_IDENTITY_POOL_ID}/attribute.repository/${GIT_REPO}"

# Workload Identity Provider の ID を取得
WORKLOAD_IDENTITY_PROVIDER=$(
  gcloud iam workload-identity-pools providers describe "${PROVIDER_NAME}" \
    --project="${PROJECT_ID}" \
    --location="global" \
    --workload-identity-pool="${POOL_NAME}" \
    --format="value(name)"
)

# github の secrets に保存するために出力
echo ${WORKLOAD_IDENTITY_PROVIDER}
```