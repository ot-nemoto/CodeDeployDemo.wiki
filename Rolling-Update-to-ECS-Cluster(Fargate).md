Clusterを作成

```sh
ecs-cli up \
  --vpc ${VPC_ID} \
  --subnets ${PUBLIC_SUBNET_IDS} \
  --cluster-config code-deploy-demo-fargate-config
```

サービスを作成しデプロイ

```sh
cat docker/ecs-fargate-params-template.yml | envsubst > docker/ecs-fargate-params.yml
```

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

アンデプロイ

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