# vpc-cloudformation (1215)

CloudFormation exercise: VPC 10.20.0.0/16 with public AND private subnets in
three AZs — six subnets in the SAME VPC:

- VPC `sandbox-vpc` 10.20.0.0/16, DNS support + hostnames
- Public (3 × /24), `MapPublicIpOnLaunch`:
  - `sandbox-subnet-public-a` 10.20.0.0/24 in eu-north-1a
  - `sandbox-subnet-public-b` 10.20.8.0/24 in eu-north-1b
  - `sandbox-subnet-public-c` 10.20.16.0/24 in eu-north-1c
- Private (3 × /24), no direct internet:
  - `sandbox-subnet-private-a` 10.20.32.0/24 in eu-north-1a
  - `sandbox-subnet-private-b` 10.20.40.0/24 in eu-north-1b
  - `sandbox-subnet-private-c` 10.20.48.0/24 in eu-north-1c
- `sandbox-subnet-reserved` 10.20.64.0/24 in eu-north-1a — the "ledigt /24": created
  but deliberately unrouted (no route table ⇒ isolated, local traffic only)
- Numbering convention (explainer.md): same type + same AZ sit next to each other —
  AZ1 public space 10.20.0–7, AZ1 private 10.20.32–39, AZ2 public 10.20.8–15, etc.
- Internet gateway `sandbox-igw` + `sandbox-rtb-public` (0.0.0.0/0), associated to the three public subnets
- Private subnets: deliberately NO internet access (no NAT gateway exists) — the
  private route tables `sandbox-rtb-private-{a,b,c}` carry no routes at all, so
  only VPC-local traffic flows. Aurora is reachable ONLY from the app instances'
  security group on `DbPort`; routing blocks everything else. (Aurora Serverless
  needs no egress; if S3 integrations etc. are ever required, add a NAT then.)
- `sandbox-sg`: SSH (22) ingress from `SshCidr` (default 0.0.0.0/0 — narrow it)
- `sandbox-asg`: EC2 Auto Scaling group on the PUBLIC subnets, LaunchTemplate with
  AL2023 (AMI resolved live via SSM
  `/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64`),
  t3.micro, ImDSv2 required; Min 2 / Desired 2 (AZ a + b) / Max 3 — the third
  AZ absorbs scale-out and AZ failure
- `sandbox-aurora`: Aurora Serverless v2 on the PRIVATE subnets — writer in
  eu-north-1a + reader in eu-north-1b, ACUs 0.5–16 per instance, master password
  auto-managed via Secrets Manager (`ManageMasterUserPassword`), reachable only
  from the ASG SG on `DbPort` (5432 pg / 3306 mysql). AZ-c reader for extra read
  headroom + as the natural failover tier: `AddAuroraReaderC=true`
- Outputs: `VpcId`, `PublicSubnetIds`, `PrivateSubnetIds`, `InternetGatewayId`,
  `PublicRouteTableId`, `PrivateRouteTableIds`, `NatGatewayId`,
  `ElasticIpAllocationId`, `DbClusterEndpoint`, `DbClusterReaderEndpoint`,
  `SshSecurityGroupId`, `LaunchTemplateId`, `AsgName`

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

Cost note: `AsgDesired=2` runs 2 real EC2 instances (free tier covers one) and the Aurora Serverless v2 cluster bills per ACU-second plus DB instance-hours; `delete-stack` removes instances and the whole DB cluster together with the rest.

Failover / scale-up levers:
- EC2: raise `AsgDesired`/`AsgMax` — the third AZ (c) is the overflow tier of the ASG zone list.
- Aurora: flip `AddAuroraReaderC=true` to add the AZ-c reader (extra read headroom
  and the natural failover target; CFN cannot inject an instance *during* a live
  failover, so this parameter is the declarative lever).

## remove

    aws --profile sandbox cloudformation delete-stack --stack-name sandbox-vpc
