- [ALB作成](#ALB作成)
- [サービスを作成しデプロイ](#サービスを作成しデプロイ)

### ALB作成

```sh
aws cloudformation create-stack \
  --stack-name code-deploy-demo-alb \
  --template-body file://code-deploy-demo-alb.yml

export TARGET_GROUP_ARN=$(aws cloudformation describe-stacks \
  --stack-name code-deploy-demo-alb \
  --query 'Stacks[].Outputs[?OutputKey==`TargetGroupArn`].OutputValue' \
  --output text)
echo ${TARGET_GROUP_ARN}
  #
```

### サービスを作成しデプロイ

```sh
ecs-cli compose \
  --project-name code-deploy-demo-ec2 \
  --file docker/docker-compose.yml \
  --ecs-params docker/ecs-ec2-params.yml \
  service up \
  --create-log-groups \
  --target-group-arn ${TARGET_GROUP_ARN} \
  --container-name app \
  --container-port 80 \
  --cluster-config code-deploy-demo-ec2-config
```