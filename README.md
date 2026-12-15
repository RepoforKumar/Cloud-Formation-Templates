# AWS CloudFormation Templates and Infrastructure Examples

A browsable collection of AWS CloudFormation examples, infrastructure patterns, and deployment references. The repository is organized by AWS service and includes examples for networking, compute, containers, storage, databases, messaging, serverless, monitoring, and multi-account operations.

> **Attribution and scope:** This repository is a fork of the official [AWS CloudFormation sample templates](https://github.com/aws-cloudformation/aws-cloudformation-templates). Most templates and examples originate from AWS and other upstream contributors. This repository is maintained as a learning and reference collection; it does not claim the upstream templates as original work, and it is not a single deployable application.

## What you can explore

- Author and validate infrastructure as code using CloudFormation YAML/JSON.
- Parameterize templates and use mappings, conditions, outputs, and intrinsic functions.
- Explore EC2, Auto Scaling, Elastic Load Balancing, VPC, ECS, EKS, S3, EFS, RDS, DynamoDB, SQS, SNS, Lambda, API Gateway, and other AWS services.
- Review container deployment patterns for Amazon ECS on EC2 and Fargate.
- Explore CloudFormation StackSets, macros, custom resources, and AWS CDK examples.
- Use `cfn-lint` locally and GitHub Actions to catch template issues before deployment.

## Repository navigation

The collection contains hundreds of files. Start with these folders:

| Folder | What it contains |
|---|---|
| [VPC](VPC/) | VPC and networking templates |
| [EC2](EC2/) | EC2 instances, initialization, networking attachments, and related examples |
| [AutoScaling](AutoScaling/) | Auto Scaling groups, rolling updates, scheduled scaling, and notifications |
| [ElasticLoadBalancing](ElasticLoadBalancing/) | Load balancer and scaling examples |
| [ECS](ECS/) | ECS clusters and services using EC2 or Fargate, with public/private network variants |
| [EKS](EKS/) | EKS cluster template and Kubernetes manifest example |
| [S3](S3/) | Bucket, access policy, replication, and static website examples |
| [SQS](SQS/) / [SNS](SNS/) | Queue, dead-letter queue, topic, and notification examples |
| [Lambda](Lambda/) / [APIGateway](APIGateway/) | Serverless functions and API Gateway integrations |
| [RDS](RDS/) / [DynamoDB](DynamoDB/) | Relational and NoSQL database examples |
| [CloudWatch](CloudWatch/) | Dashboards and monitoring examples |
| [CloudFormation/StackSets](CloudFormation/StackSets/) | Multi-account and multi-region StackSets examples |
| [CloudFormation/StackSets-CDK](CloudFormation/StackSets-CDK/) | AWS CDK project for StackSets with pipeline and monitoring stacks |
| [CloudFormation/MacrosExamples](CloudFormation/MacrosExamples/) | CloudFormation macro examples |
| [CloudFormation/CustomResources](CloudFormation/CustomResources/) | Lambda-backed custom resource examples |
| [RainModules](RainModules/) | Modular templates for use with AWS CloudFormation Rain |
| [Solutions](Solutions/) | Larger reference solutions and service integrations |

## Recommended starting points

These are useful examples to inspect first. They are upstream sample templates, so review their parameters, permissions, resource types, and current AWS service requirements before deployment.

| Example | Path | Concepts |
|---|---|---|
| Secure S3 bucket pattern | [S3/compliant-bucket.yaml](S3/compliant-bucket.yaml) | Encryption, versioning, public access block, access logging, replication, and transport security |
| SQS standard queue | [SQS/SQSStandardQueue.yaml](SQS/SQSStandardQueue.yaml) | Queue configuration, retention, encryption, and optional dead-letter queue |
| ECS Fargate cluster | [ECS/FargateLaunchType/clusters/public-vpc.yaml](ECS/FargateLaunchType/clusters/public-vpc.yaml) | ECS cluster and Fargate-oriented networking |
| ECS Fargate service | [ECS/FargateLaunchType/services/public-service.yaml](ECS/FargateLaunchType/services/public-service.yaml) | Service and load balancer pattern |
| API Gateway + Lambda | [APIGateway/apigateway_lambda_integration.yaml](APIGateway/apigateway_lambda_integration.yaml) | REST API, request mapping, Lambda integration and IAM permissions |
| Multi-AZ Auto Scaling | [AutoScaling/AutoScalingMultiAZWithNotifications.yaml](AutoScaling/AutoScalingMultiAZWithNotifications.yaml) | Load balancing, scaling policies, SNS notifications and EC2 |
| StackSets with CDK | [CloudFormation/StackSets-CDK/README.md](CloudFormation/StackSets-CDK/README.md) | Multi-account/multi-region deployment and CI/CD architecture |

Some templates are older examples and may reference legacy AMIs, runtimes, instance families, or resource properties. The EC2 SSH sample, for example, should not be deployed with a broad SSH CIDR. Treat every template as source material to review, not a guarantee of current best practice.

## Prerequisites

For local inspection and linting:

- Git
- Python 3.10 or newer
- AWS CloudFormation Linter (`cfn-lint`)

For deployment:

- An AWS account and an appropriately permissioned IAM identity.
- AWS CLI v2 configured with a profile or another approved credential provider.
- The permissions required by the specific template and its resources.
- Existing VPCs, subnets, key pairs, certificates, IAM roles, or other prerequisites where the template parameters require them.

Avoid using the AWS root user or long-lived access keys. Use least-privilege roles and follow your organization's change approval process.

## Clone the repository

```bash
git clone https://github.com/RepoforKumar/Cloud-Formation-Templates.git
cd Cloud-Formation-Templates
```

## Validate a template locally

Create and activate a Python virtual environment (recommended):

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install cfn-lint
```

Linux/macOS:

```bash
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install cfn-lint
```

Lint an individual template:

```bash
cfn-lint S3/compliant-bucket.yaml
cfn-lint SQS/SQSStandardQueue.yaml
cfn-lint APIGateway/apigateway_lambda_integration.yaml
```

Validate a template with the AWS CLI (this checks CloudFormation template structure; it does not create resources):

```bash
aws cloudformation validate-template \
  --template-body file://SQS/SQSStandardQueue.yaml \
  --region ap-south-1
```

Some templates use transforms, macros, nested stacks, packaged assets, or external resources. Local linting and `validate-template` do not prove that a complete deployment will succeed.

## Deploy a template (optional)

**Only deploy after reviewing the entire template and understanding the resources, permissions, network exposure, and cost.** Use a non-production account or sandbox.

Example using the SQS sample:

```bash
aws cloudformation deploy \
  --template-file SQS/SQSStandardQueue.yaml \
  --stack-name cfn-sqs-learning-demo \
  --capabilities CAPABILITY_IAM \
  --region ap-south-1
```

This command is illustrative. If the template requires parameters, pass them using `--parameter-overrides`. If it creates named IAM resources, review whether `CAPABILITY_NAMED_IAM` is required. Do not add capabilities blindly.

Inspect stack status and outputs:

```bash
aws cloudformation describe-stacks \
  --stack-name cfn-sqs-learning-demo \
  --region ap-south-1
```

Delete the stack when finished:

```bash
aws cloudformation delete-stack \
  --stack-name cfn-sqs-learning-demo \
  --region ap-south-1

aws cloudformation wait stack-delete-complete \
  --stack-name cfn-sqs-learning-demo \
  --region ap-south-1
```

Check the AWS console for resources that may not be removed automatically, retained resources, or resources created outside the stack. AWS charges may continue until all billable resources are removed.

## GitHub Actions validation

The repository includes a lightweight workflow that installs `cfn-lint` and lints a small set of representative templates when relevant files change.

- It runs on GitHub-hosted runners.
- It does not need AWS credentials.
- It does not create, update, or delete AWS resources.
- It is a focused sample check, not a full validation of all templates in this large upstream collection.

See [GitHub Actions](.github/workflows/) for workflow details and run history.

## Security and cost checklist

Before deploying any template:

1. Read the full template and all linked nested templates or scripts.
2. Check every IAM policy for least privilege.
3. Review security group ingress/egress, public IP assignment, subnet routing, and load balancer exposure.
4. Replace broad SSH access with a trusted CIDR or use Systems Manager Session Manager where appropriate.
5. Review AMI IDs, SSM parameter paths, operating system versions, Lambda runtimes, and container image tags for current support.
6. Avoid hard-coded secrets. Use Secrets Manager, Systems Manager Parameter Store, or another approved secrets solution.
7. Review encryption, logging, backup, deletion policies, and data retention.
8. Estimate costs for EC2, NAT gateways, load balancers, EBS, RDS, EKS, and other billable services.
9. Test stack creation, updates, rollback, and deletion in a sandbox before considering production use.

## Troubleshooting

| Problem | What to check |
|---|---|
| Template validation fails | Run `cfn-lint`; inspect line numbers and resource property types. |
| Stack creation fails | Review CloudFormation stack events; the first failed resource often explains the root cause. |
| Access denied | Check the caller identity and ensure its role allows the required CloudFormation and service API actions. |
| Parameter validation error | Confirm parameter type, allowed values, ARN format, Region, and referenced resource IDs. |
| Resource already exists | Check globally unique names and existing resources in the account/Region. |
| Stack deletion is blocked | Review deletion policies, retained resources, dependencies, and service-specific cleanup requirements. |

## Contributing and upstream updates

This repository follows the structure and conventions of the upstream AWS sample collection. For original template history, ownership, contribution guidance, and the latest official examples, see:

- [AWS CloudFormation sample templates](https://github.com/aws-cloudformation/aws-cloudformation-templates)
- [AWS CloudFormation documentation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html)
- [CloudFormation Linter (cfn-lint)](https://github.com/aws-cloudformation/cfn-lint)
- [CloudFormation Guard](https://github.com/aws-cloudformation/cloudformation-guard)
- [AWS CloudFormation Rain](https://github.com/aws-cloudformation/rain)

## License and notices

The upstream project is licensed under Apache-2.0. This fork retains the upstream [LICENSE.txt](LICENSE.txt) and [NOTICE.txt](NOTICE.txt) files and other applicable per-directory license notices. Refer to those files and the relevant upstream project for attribution and license details.

---

Maintained as an AWS infrastructure-as-code learning and reference repository. Examples are not certified production architectures, and deployment success has not been asserted for every template in this collection.
