# ECR
### リポジトリを作成

```sh
aws ecr create-repository --repository-name code-deploy-demo
```

### イメージを作成
```sh
git clone https://github.com/ot-nemoto/CodeDeployDemo.git
cd CodeDeployDemo

REPOSITORY_URI=$(aws ecr describe-repositories \
  --repository-names code-deploy-demo \
  --query 'repositories[].repositoryUri' \
  --output text)

# TagはコミットID
IMAGE_TAG=$(git show -s --format=%h)

docker build -t ${REPOSITORY_URI}:latest ./docker

docker tag ${REPOSITORY_URI}:latest ${REPOSITORY_URI}:${IMAGE_TAG}
```

### イメージをプッシュ

```sh
docker push ${REPOSITORY_URI}:latest
docker push ${REPOSITORY_URI}:${IMAGE_TAG}
```