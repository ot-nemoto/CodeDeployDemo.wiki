Clusterを作成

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

サービスを作成しデプロイ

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
アンデプロイ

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