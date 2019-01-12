- [CodeDeployの準備](https://github.com/ot-nemoto/CodeDeployDemo/wiki/Prepare-CodeDeploy)
- [CodeDeploy用EC2インスタンスの作成](#CodeDeploy用EC2インスタンスの作成)
- [アプリケーションの作成](#アプリケーションの作成)
- [デプロイグループの作成](#デプロイグループの作成)
- [デプロイ](#デプロイ)
- [デプロイされたことの確認](#デプロイされたことの確認)

# EC2

### CodeDeploy用EC2インスタンスの作成

```sh
cat << EOT > instance-setup.sh
#!/bin/bash
yum -y update
yum install -y ruby
cd /home/ec2-user
curl -O https://aws-codedeploy-ap-northeast-1.s3.amazonaws.com/latest/install
chmod +x ./install
./install auto
EOT

# ami-02e680c4540db351e: Amazon Linux 2 AMI (HVM), SSD Volume Type
aws ec2 run-instances \
  --image-id ami-02e680c4540db351e \
  --user-data file://instance-setup.sh \
  --count 1 \
  --instance-type t2.micro \
  --iam-instance-profile Name=CodeDeployDemo-EC2-Instance-Profile \
  --security-groups CodeDeployDemo-Security-Group \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=CodeDeployInPlaceInstancesDemo}]' 'ResourceType=volume,Tags=[{Key=Name,Value=CodeDeployInPlaceInstancesDemo}]'
```

# CodeDeploy

### アプリケーションの作成

```
aws deploy create-application \
  --application-name CodeDeployInPlaceInstancesDemo-App
```

### デプロイグループの作成

```sh
aws deploy create-deployment-group \
  --application-name CodeDeployInPlaceInstancesDemo-App \
  --ec2-tag-filters Key=Name,Type=KEY_AND_VALUE,Value=CodeDeployInPlaceInstancesDemo \
  --deployment-group-name CodeDeployInPlaceInstancesDemo-DepGrp \
  --service-role-arn $(aws iam get-role --role-name CodeDeployServiceRole --query 'Role.Arn' --output text)
```

### デプロイ

```sh
aws deploy create-deployment \
  --application-name CodeDeployInPlaceInstancesDemo-App \
  --deployment-config-name CodeDeployDefault.OneAtATime \
  --deployment-group-name CodeDeployInPlaceInstancesDemo-DepGrp \
  --github-location repository=ot-nemoto/CodeDeployDemo,commitId=e22cc3c5494cfacd9b95c6788259903350ebe0b1
```

### デプロイされたことの確認

以下で出力されるパブリックドメイン名にブラウザでアクセス

```sh
aws ec2 describe-instances \
  --filters Name=tag:Name,Values=CodeDeployInPlaceInstancesDemo Name=instance-state-name,Values=running \
  --query 'Reservations[].Instances[].PublicDnsName'
```