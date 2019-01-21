# ECS-cli
### インストール

```sh
sudo curl -o /usr/local/bin/ecs-cli https://s3.amazonaws.com/amazon-ecs-cli/ecs-cli-linux-amd64-latest
sudo chmod +x /usr/local/bin/ecs-cli
ecs-cli --version
  # ecs-cli version 1.12.1 (e70f1b1)
```

### プロファイルの設定

```sh
ecs-cli configure profile \
  --access-key $AWS_ACCESS_KEY_ID \
  --secret-key $AWS_SECRET_ACCESS_KEY \
  --profile-name code-deploy-demo-profile
```

### クラスタの設定

```sh
# EC2インスタンス用コンフィグ
ecs-cli configure \
  --cluster code-deploy-demo-ec2 \
  --region $region \
  --default-launch-type EC2 \
  --config-name code-deploy-demo-ec2-config

# Fargate用コンフィグ
ecs-cli configure \
  --cluster code-deploy-demo-fargate \
  --region $region \
  --default-launch-type FARGATE \
  --config-name code-deploy-demo-fargate-config
```