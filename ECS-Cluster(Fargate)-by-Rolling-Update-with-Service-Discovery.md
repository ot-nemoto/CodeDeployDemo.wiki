### サービスを作成しデプロイ

```sh
ecs-cli compose \
  --project-name code-deploy-demo-fargate \
  --file docker/docker-compose.yml \
  --ecs-params docker/ecs-fargate-params.yml \
  service up \
  --vpc ${VPC_ID} \
  --create-log-groups \
  --private-dns-namespace example.com \
  --enable-service-discovery \
  --cluster-config code-deploy-demo-fargate-config
```