# vpc-cloudformation (1215)

CloudFormation exercise: VPC 10.20.0.0/16 with public AND private subnets in
three AZs — six subnets in the SAME VPC:

- VPC `sandbox-vpc` 10.20.0.0/16, DNS support + hostnames
- Public (3 × /24), `MapPublicIpOnLaunch`:
  - `sandbox-subnet-public-a` 10.20.0.0/24 in eu-north-1a
  - `sandbox-subnet-public-b` 10.20.1.0/24 in eu-north-1b
  - `sandbox-subnet-public-c` 10.20.2.0/24 in eu-north-1c
- Private (3 × /24), no direct internet:
  - `sandbox-subnet-private-a` 10.20.32.0/24 in eu-north-1a
  - `sandbox-subnet-private-b` 10.20.33.0/24 in eu-north-1b
  - `sandbox-subnet-private-c` 10.20.34.0/24 in eu-north-1c
- CIDR scheme: public = 10.20.{0..2}.0/24, private = 10.20.{32..34}.0/24
  (AZ 1/2/3 in reading order; the 32+ gap leaves room for future tiers)
- Internet gateway `sandbox-igw` + `sandbox-rtb-public` (0.0.0.0/0), associated to the three public subnets
- Egress for the private subnets: ONE NAT gateway `sandbox-natgw` in `subnet-public-a`
  (elastic IP included), with private route tables `sandbox-rtb-private-{a,b,c}`
  (0.0.0.0/0 → NAT). `AddNatGateway=false` strips the NAT + routes, leaving the
  private subnets fully isolated (local traffic only).
- `sandbox-sg`: SSH (22) ingress from `SshCidr` (default 0.0.0.0/0 — narrow it)
- `sandbox-asg`: EC2 Auto Scaling group on the PUBLIC subnets, LaunchTemplate with
  AL2023 (AMI resolved live via SSM
  `/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64`),
  t3.micro, ImDSv2 required; Min 1 / Desired 3 / Max 3 = one instance per AZ
- Outputs: `VpcId`, `PublicSubnetIds`, `PrivateSubnetIds`, `InternetGatewayId`,
  `PublicRouteTableId`, `PrivateRouteTableIds`, `NatGatewayId`,
  `ElasticIpAllocationId`, `SshSecurityGroupId`, `LaunchTemplateId`, `AsgName`

Region target: eu-north-1 (the `ZoneBase` parameter defaults to `eu-north-1`). This repo is a standalone exercise artifact — it is not bound to the sandbox account (whose SCP limits it to us-east-1) and nothing here has been deployed to AWS.

Bare `aws` rides the `~/bin/aws` wrapper (HTTP bridge proxy); the `HTTP_PROXY=... /usr/bin/aws` prefix form is equivalent.

## deploy

    aws --profile sandbox cloudformation deploy \
      --template-file template.yaml \
      --stack-name sandbox-vpc

Override params:

    ... --parameter-overrides ZoneBase=us-west-2 VpcCidr=10.30.0.0/16 AddNatGateway=false KeyName=sandbox-key SshCidr=1.2.3.4/32 AsgDesired=1

## verify

    aws --profile sandbox cloudformation describe-stacks --stack-name sandbox-vpc \
      --query 'Stacks[0].Outputs' --output table

    # instance spread across the three public AZs
    aws --profile sandbox describe-auto-scaling-groups --auto-scaling-group-names sandbox-asg \
      --query 'AutoScalingGroups[0].Instances[].[InstanceId,AvailabilityZone,LifecycleState]' \
      --output table

SSH: create/keep a key pair first — `aws --profile sandbox ec2 create-key-pair --key-name sandbox-key --query 'KeyMaterial' --output text > ~/sandbox-key.pem && chmod 400 ~/sandbox-key.pem` — and pass `KeyName=sandbox-key`; leaving it empty launches instances with no SSH key.

Cost note: `AsgDesired=3` runs 3 real EC2 instances continuously (free tier covers one), plus the NAT gateway and its elastic IP bill hourly when deployed; `delete-stack` removes instances, NAT and EIP together with the rest.

## remove

    aws --profile sandbox cloudformation delete-stack --stack-name sandbox-vpc
