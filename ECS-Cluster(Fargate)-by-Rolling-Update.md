- [ECS-cliのインストールと設定](https://github.com/ot-nemoto/CodeDeployDemo/wiki/Install-ecs-cli)
- [Dockerイメージの作成とECRへプッシュ](https://github.com/ot-nemoto/CodeDeployDemo/wiki/Push-Image-to-Amazon-ECR)
- [ECSクラスタを構築するVPC等を作成](https://github.com/ot-nemoto/CodeDeployDemo/wiki/Create-ECS-Vpc)
- [クラスタを作成](#クラスタを作成)
- [サービスを作成しデプロイ](#サービスを作成しデプロイ)

# ECS
### クラスタを作成

```sh
ecs-cli up \
  --vpc ${VPC_ID} \
  --subnets ${PUBLIC_SUBNET_IDS} \
  --cluster-config code-deploy-demo-fargate-config
```

### サービスを作成しデプロイ

```sh
cat docker/ecs-fargate-params-template.yml | envsubst > docker/ecs-fargate-params.yml
```

- [ALBを使う場合はこちら](https://github.com/ot-nemoto/CodeDeployDemo/wiki/ECS-Cluster(Fargate)-by-Rolling-Update-with-ALB)
- [ServiceDiscoveryを使う場合はこちら](https://github.com/ot-nemoto/CodeDeployDemo/wiki/ECS-Cluster(Fargate)-by-Rolling-Update-with-Service-Discovery)

```sh
ecs-cli compose \
  --project-name code-deploy-demo-fargate \
  --file docker/docker-compose.yml \
  --ecs-params docker/ecs-fargate-params.yml \
  service up \
  --create-log-groups \
  --cluster-config code-deploy-demo-fargate-config
```

---
### アンデプロイ

```sh
ecs-cli compose \
  --project-name code-deploy-demo-fargate \
  --file docker/docker-compose.yml \
  --ecs-params docker/ecs-fargate-params.yml \
  service down \
  --cluster-config code-deploy-demo-fargate-config

ecs-cli down \
  --cluster-config code-deploy-demo-fargate-config
```