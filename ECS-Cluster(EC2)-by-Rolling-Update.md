- [ECS-cliのインストールと設定](https://github.com/ot-nemoto/CodeDeployDemo/wiki/Install-ecs-cli)
- [Dockerイメージの作成とECRへプッシュ](https://github.com/ot-nemoto/CodeDeployDemo/wiki/Push-Image-to-Amazon-ECR)
- [ECSクラスタを構築するVPC等を作成](https://github.com/ot-nemoto/CodeDeployDemo/wiki/Create-ECS-Vpc)
- [クラスタを作成](#クラスタを作成)
- [サービスを作成しデプロイ](#サービスを作成しデプロイ)

# ECS
### クラスタを作成

```sh
ecs-cli up \
  --capability-iam \
  --size 1 \
  --instance-type t2.micro \
  --vpc ${VPC_ID} \
  --subnets ${PUBLIC_SUBNET_IDS} \
  --security-group ${SECURITY_GROUP_ID} \
  --cluster-config code-deploy-demo-ec2-config
```

### サービスを作成しデプロイ

- [ALBを使う場合はこちら](https://github.com/ot-nemoto/CodeDeployDemo/wiki/ECS-Cluster(EC2)-by-Rolling-Update-with-ALB)

```sh
ecs-cli compose \
  --project-name code-deploy-demo-ec2 \
  --file docker/docker-compose.yml \
  --ecs-params docker/ecs-ec2-params.yml \
  service up \
  --create-log-groups \
  --cluster-config code-deploy-demo-ec2-config
```

---
### アンデプロイ

```sh
ecs-cli compose \
  --project-name code-deploy-demo-ec2 \
  --file docker/docker-compose.yml \
  --ecs-params docker/ecs-ec2-params.yml \
  service down \
  --cluster-config code-deploy-demo-ec2-config

ecs-cli down \
  --cluster-config code-deploy-demo-ec2-config
```