## 目次

1. 前提
2. サービス有効化
3. サービスの作成 (初回デプロイ)
4. github actions によるデプロイのための準備

## 1. 前提

- GCP にてプロジェクトが作成されていること
- プロジェクトの編集権限のあるアカウントを持っていること
- ローカルにて gcloud-cli がインストールされ、`gcloud auth login` などで認証が済んでいること

## 2. サービスの有効化

有効化する必要があるのか以下のサービス
- Artifact Resigtry
- Cloud Run
- IAM

```
PROJECT_ID="" # sample-project-123456

# それぞれのサービスを有効化
gcloud services enable artifactregistry.googleapis.com \
  --project="${PROJECT_ID}"
gcloud services enable run.googleapis.com \
  --project="${PROJECT_ID}"
gcloud services enable iamcredentials.googleapis.com \
  --project="${PROJECT_ID}"
```

## 3. サービスの作成 (初回デプロイ)

Cloud Run はサービス作成時に色々と設定がある。  
初回デプロイはコンソール上で手動で行うのがよさそう。  

- 手順
  - ローカルから Artifact Registry のレポジトリを作成
  - ローカルから Artifact Registry にイメージをプッシュ
  - GCP のコンソール上でサービスを新規作成

```
REPOSITORY_NAME="" # repo-name
IMAGE_NAME="" # image-name
REGION="asia-northeast1" # asia-northeast1
IMAGE_URL="${REGION}-docker.pkg.dev/${PROJECT_ID}/${REPOSITORY_NAME}/${IMAGE_NAME}"

# レポジトリの作成
gcloud artifacts repositories create ${REPOSITORY_NAME} \
  --project="${PROJECT_ID}" \
  --repository-format="docker" \
  --location="asia-northeast1" \
  --description="Docker repository"

# docker を push できるようにするための auth
gcloud auth configure-docker asia-northeast1-docker.pkg.dev \
  --project="${PROJECT_ID}"

# 1度ローカルからイメージを push
docker build -t ${IMAGE_URL}:init --build-arg ENV="production" ./
docker build -t ${IMAGE_URL}:init ./
docker push ${IMAGE_URL}:init
```

上記にてイメージをプッシュできたら、コンソール上で Cloud Run にて新規サービスを作成する。

## 4. github actions によるデプロイのための準備

- 参考URL
  - [Authenticate to Google Cloud · Actions · GitHub Marketplace](https://github.com/marketplace/actions/authenticate-to-google-cloud)
  - [Deploy to Cloud Run · Actions · GitHub Marketplace](https://github.com/marketplace/actions/deploy-to-cloud-run)
  - [Set up gcloud Cloud SDK environment · Actions · GitHub Marketplace](https://github.com/marketplace/actions/set-up-gcloud-cloud-sdk-environment)

- 手順
  - 以下を参考にして Workload Identity 連携の設定を行う (非常に重要な手順がここだと思われる)
    - [#setting-up-workload-identity-federation](https://github.com/marketplace/actions/authenticate-to-google-cloud#setting-up-workload-identity-federation)
  - Artifact Registry へのプッシュは以下の記述がそのまま使える
    - [#authenticating-to-container-registry-and-artifact-registry](https://github.com/marketplace/actions/authenticate-to-google-cloud#authenticating-to-container-registry-and-artifact-registry)
  - Cloud Run のデプロイは以下を参考に試してみているが、今はまだうまくデプロイができていない (Workload Identity にこだわって設定していたが、うまくいかなかった)
    - [Deploy to Cloud Run · Actions · GitHub Marketplace](https://github.com/marketplace/actions/deploy-to-cloud-run)