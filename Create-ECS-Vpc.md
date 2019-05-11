# CloudFormation
### VPCを作成

```sh
aws cloudformation create-stack \
  --stack-name code-deploy-demo-vpc \
  --template-body file://code-deploy-demo-vpc.yml
```

*VpcId取得*
```sh
export VPC_ID=$(aws cloudformation describe-stacks \
  --stack-name code-deploy-demo-vpc \
  --query 'Stacks[].Outputs[?OutputKey==`VPC`].OutputValue' \
  --output text)
echo ${VPC_ID}
  #
```

*SubnetIds取得*
```sh
export PUBLIC_SUBNET_IDS=$(aws cloudformation describe-stacks \
  --stack-name code-deploy-demo-vpc \
  --query 'Stacks[].Outputs[?OutputKey==`PublicSubnets`].OutputValue' \
  --output text)

export SUBNET_ID_1=$(echo ${PUBLIC_SUBNET_IDS} | cut -d, -f1)
export SUBNET_ID_2=$(echo ${PUBLIC_SUBNET_IDS} | cut -d, -f2)
echo ${SUBNET_ID_1}; echo ${SUBNET_ID_2}
  #
```

*SecurityGroupId取得*
```sh
export SECURITY_GROUP_ID=$(aws cloudformation describe-stacks \
  --stack-name code-deploy-demo-vpc \
  --query 'Stacks[].Outputs[?OutputKey==`SecurityGroup`].OutputValue' \
  --output text)
echo ${SECURITY_GROUP_ID}
  #
```