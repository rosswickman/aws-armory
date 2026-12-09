# AWS Armory

![review](https://github.com/rosswickman/aws-armory/actions/workflows/trunk.yaml/badge.svg)
![standards](https://github.com/rosswickman/aws-armory/actions/workflows/standards.yaml/badge.svg)

Public, ready-to-use AWS CloudFormation templates, policies and scripts.

Everything here is free to use under the [LICENSE](LICENSE). Review each template before you deploy it to your own accounts.

## Using the templates

Deploy from a checkout of this repo, or publish the files to an S3 bucket you control and pass that bucket's path-style URL as `TemplateURL`. CloudFormation accepts an S3 URL for `TemplateURL`. When a bucket name contains dots, use the path-style form (`https://s3.<region>.amazonaws.com/<bucket>/<key>`). Virtual-hosted URLs fail TLS validation for those names.

Example: deploy the IAM password policy from a local file.

```bash
aws cloudformation deploy --stack-name iam-password-policy \
  --template-file iam/templates/iam-settings-password-policy.yaml \
  --capabilities CAPABILITY_NAMED_IAM
```

Download the foundation template set from a bucket you host. `ASSET_BASE_URL` is required. The scripts do not call a default host.

```bash
ASSET_BASE_URL=https://s3.<region>.amazonaws.com/<your-bucket> \
  ./foundation/scripts/foundation-sync-curl.sh
```

StackSet templates that nest other templates (`iam/templates/stackset-iam-cloudformation-roles.yaml` and `organizations/templates/stackset-sh-organization-foundation.yaml`) take `pAssetBaseUrl`, the same path-style base URL with no trailing slash.

## Hosting

- **Bucket:** create one from [`s3/templates/bucket-asset-hosting.yaml`](s3/templates/bucket-asset-hosting.yaml). `pBucketName` defaults to `aws-armory-assets`. The bucket is public-read. Deploy it in the region that should serve the templates.
- **Domain:** optional. If you put CloudFront in front of the bucket, pass the distribution ID as `pDistributionId`.
- **Publishing:** [`.github/workflows/sync-resources.yaml`](.github/workflows/sync-resources.yaml) can sync this repo to a bucket you own. The upload job stays skipped until repository variable `ASSET_SYNC_ENABLED` is `true`. It then assumes the role in the `PA_DELIVER` secret, syncs to `ASSET_BUCKET_NAME` in `ASSET_BUCKET_REGION`, and invalidates CloudFront when `CLOUDFRONT_DISTRIBUTION_ID` is set.

## Layout

Resources are grouped by AWS service, then by type:

```text
<service>/
├── templates/   CloudFormation templates (.yaml only)
├── scripts/     Python (boto3) and shell scripts
└── policies/    JSON policy documents (SCPs, RCPs)
```

A subfolder inside `templates/` groups the parts of one solution, for example `iam/templates/github/`.

| Directory        | Contents                                                                      |
| ---------------- | ----------------------------------------------------------------------------- |
| `account/`       | Account contact information                                                   |
| `automation/`    | Foundational GitHub automation                                                |
| `backup/`        | Organization AWS Backup KMS key                                               |
| `billing/`       | Cost and Usage Report bucket, budget alerts and reports                       |
| `cloudformation/`| Stack termination protection                                                  |
| `config/`        | AWS Config: organization and Control Tower deployments, cleanup script        |
| `control-tower/` | Control Tower KMS key, security event alerting                                |
| `ec2/`           | EBS encryption and public-sharing block, application ALB                      |
| `foundation/`    | Scripts that download the foundation template set                             |
| `identity-center/` | AI programmatic-access permission sets for AWS TEAM ([details](identity-center/templates/ai/README.md)) |
| `iam/`           | Password policy, CloudFormation and support roles, Access Analyzer, GitHub OIDC |
| `organizations/` | Organization foundation StackSet, SCPs and RCPs                               |
| `s3/`            | Shared asset and service log buckets                                          |
| `security-hub/`  | Delegation of security services to the audit account                         |
| `ssm/`           | SSM document public-sharing block                                             |
| `vpc/`           | Default VPC, endpoints, flow logs, default VPC removal                        |

## Template standards

Every template follows the CloudFormation standard checked in CI:

- `.yaml` files only, with sections in the order `AWSTemplateFormatVersion`, `Description`, `Metadata`, `Parameters`, `Mappings`, `Conditions`, `Resources`, `Outputs`.
- Logical names are prefixed `p` (parameters), `r<ResourceType>` (resources), `c` (conditions), `o` (outputs), `m` (mappings) and `meta` (metadata).
- Every taggable resource carries the tag `GitHub: rosswickman/aws-armory`, and every output is exported as `${AWS::StackName}-<oName>`.
- No hardcoded account IDs, secrets or open security groups. Values you need to change are parameters with constraints.

Scripts take their settings from environment variables, documented at the top of each script.

## Contributing

- Put new files in `<service>/templates/`, `<service>/scripts/` or `<service>/policies/`.
- Use the AWS service name in lowercase with hyphens (`control-tower`, `security-hub`).
- Nothing client-specific goes here: no account IDs, org IDs, client names or internal role names. That material belongs in the private `arsenal` repo.
- Follow [CONTRIBUTING.md](CONTRIBUTING.md) and run its checks before opening a pull request.
