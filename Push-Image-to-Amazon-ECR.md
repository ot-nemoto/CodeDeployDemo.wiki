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

docker build -t ${REPOSITORY_URI}:latest -f docker/Dockerfile .

docker tag ${REPOSITORY_URI}:latest ${REPOSITORY_URI}:${IMAGE_TAG}

docker images
  # REPOSITORY                                                           TAG                 IMAGE ID            CREATED             SIZE
  # 123456789012.dkr.ecr.ap-northeast-1.amazonaws.com/code-deploy-demo   5799662             61d22dcdea60        37 seconds ago      132MB
  # 123456789012.dkr.ecr.ap-northeast-1.amazonaws.com/code-deploy-demo   latest              61d22dcdea60        37 seconds ago      132MB
  # httpd                                                                2.4                 b7cc370ac278        3 days ago          132MB
```

### イメージをプッシュ

```sh
$(aws ecr get-login --region ${REGION} --no-include-email)
  # Login Succeeded

docker push ${REPOSITORY_URI}
```