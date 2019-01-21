- [ALB作成](#ALB作成)
- [サービスを作成しデプロイ](#サービスを作成しデプロイ)

### ALB作成

```sh
aws cloudformation create-stack \
  --stack-name code-deploy-demo-alb \
  --template-body file://code-deploy-demo-alb.yml \
  --parameters ParameterKey=TargetType,ParameterValue=ip

export TARGET_GROUP_ARN=$(aws cloudformation describe-stacks \
  --stack-name code-deploy-demo-alb \
  --query 'Stacks[].Outputs[?OutputKey==`TargetGroupArn`].OutputValue' \
  --output text)
```

### サービスを作成しデプロイ

```sh
ecs-cli compose \
  --project-name code-deploy-demo-fargate \
  --file docker/docker-compose.yml \
  --ecs-params docker/ecs-fargate-params.yml \
  service up \
  --create-log-groups \
  --target-group-arn ${TARGET_GROUP_ARN} \
  --container-name app \
  --container-port 80 \
  --cluster-config code-deploy-demo-fargate-config
```