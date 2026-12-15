# vpc-cloudformation (1215)

CloudFormation mirror of the sandbox VPC + subnets built with CLI steps,
extended to three AZs — all in the SAME VPC:

- VPC `sandbox-vpc` 10.0.0.0/16, DNS support + hostnames
- `sandbox-subnet-a` 10.0.1.0/24 in eu-north-1a (public: `MapPublicIpOnLaunch`)
- `sandbox-subnet-b` 10.0.2.0/24 in eu-north-1b (public)
- `sandbox-subnet-c` 10.0.3.0/24 in eu-north-1c (public)
- Internet gateway `sandbox-igw` + `sandbox-rtb` (0.0.0.0/0), associated to all three subnets
- `sandbox-sg`: SSH (22) ingress from `SshCidr` (default 0.0.0.0/0 — narrow it)
- `sandbox-asg`: EC2 Auto Scaling group, LaunchTemplate with AL2023 (AMI resolved live
  via SSM `/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64`),
  t3.micro, ImDSv2 required; Min 1 / Desired 3 / Max 3 = one instance per AZ
- Outputs: `VpcId`, `SubnetIds` (comma-joined), `InternetGatewayId`, `RouteTableId`,
  `SshSecurityGroupId`, `LaunchTemplateId`, `AsgName`

Region target: eu-north-1 (the `ZoneBase` parameter defaults to `eu-north-1`). This repo is a standalone exercise artifact — it is not bound to the sandbox account (whose SCP limits it to us-east-1) and nothing here has been deployed to AWS.

Bare `aws` rides the `~/bin/aws` wrapper (HTTP bridge proxy); the `HTTP_PROXY=... /usr/bin/aws` prefix form is equivalent.

## deploy

    aws --profile sandbox cloudformation deploy \
      --template-file template.yaml \
      --stack-name sandbox-vpc

Override params:

    ... --parameter-overrides ZoneBase=us-west-2 KeyName=sandbox-key SshCidr=1.2.3.4/32 AsgDesired=1

## verify

    aws --profile sandbox cloudformation describe-stacks --stack-name sandbox-vpc \
      --query 'Stacks[0].Outputs' --output table

    # instance spread across the three AZs
    aws --profile sandbox describe-auto-scaling-groups --auto-scaling-group-names sandbox-asg \
      --query 'AutoScalingGroups[0].Instances[].[InstanceId,AvailabilityZone,LifecycleState]' \
      --output table

SSH: create/keep a key pair first — `aws --profile sandbox ec2 create-key-pair --key-name sandbox-key --query 'KeyMaterial' --output text > ~/sandbox-key.pem && chmod 400 ~/sandbox-key.pem` — and pass `KeyName=sandbox-key`; leaving it empty launches instances with no SSH key.

Cost note: `AsgDesired=3` runs 3 real EC2 instances continuously (free tier covers one); `delete-stack` terminates them all.

## remove

    aws --profile sandbox cloudformation delete-stack --stack-name sandbox-vpc
