# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a **CloudFormation template repository** with one root template that publishes an API Gateway custom domain on a subdomain (`<SubDomainName>.<DomainName>`, for example `api.example.com`).

**Key characteristics:**

- Root CloudFormation template (`cloudformation/template.yaml`), deployed directly; it is not a nested stack and is not uploaded to S3
- ACM certificate with DNS validation in a Route 53 hosted zone
- Regional API Gateway custom domain with TLS 1.2
- Route 53 A alias record for the subdomain
- Base path mapping from the domain root to a REST API stage
- For CI builds only: a regional REST API with a `GET /<ResourcePathPart>` method backed by a `MOCK` integration, a deployment, and a stage
- CI pipeline deploys the template through a reusable workflow, using AWS OIDC for keyless authentication

## Project Structure

```text
cloudformation/
├── template.yaml                  # Root template: ACM cert, API Gateway custom domain, Route 53 record, CI-only REST API
├── parameters.json                # Parameter values used by the CI pipeline
└── stack-config.json              # Stack name, template path, and parameter file path used by CI

.github/workflows/
├── ci.yaml                        # CI build: loads stack config and calls the reusable CI build workflow; generates changelog; creates release
├── claude.yaml                    # Claude Code workflow
├── claude-code-review.yaml        # Claude Code review workflow
├── create-branch.yaml             # Auto-create feature branches from issues
├── notify.yaml                    # Notifications
└── setup-environments.yaml        # GitHub environment setup

CHANGELOG.md                       # Generated changelog
CONTRIBUTING.md                    # Contribution guidelines
README.md                          # Template documentation and usage examples
```

## Template Parameters

Defined in `cloudformation/template.yaml`:

| Parameter | Default | Purpose |
| --- | --- | --- |
| `DomainName` | `aws-projects.site` | Base domain. Must be the name of the Route 53 hosted zone. |
| `SubDomainName` | `api` | Subdomain label. The custom domain is `<SubDomainName>.<DomainName>`. |
| `HostedZoneId` | `Z04971833SSSXE4CFQ3M` | Public Route 53 hosted zone for `DomainName`. Used for certificate validation and the alias record. |
| `StageName` | `v1` | Stage that the custom domain maps to. |
| `ResourcePathPart` | `health` | Path segment of the mock resource (CI builds only). |
| `CiSuffix` | `""` | Empty for a non-CI deployment. Non-empty marks a CI build (condition `IsCiBuild`) and is appended to the REST API name. |
| `RestApiId` | `""` | Existing REST API to map to the domain. Used only when `CiSuffix` is empty. |

## Conditions

- `IsCiBuild`: `CiSuffix` is non-empty. Controls the REST API, resource, method, deployment, and stage.
- `HasBasePathMapping`: `IsCiBuild` or `RestApiId` is non-empty. Controls `ApiGatewayBasePathMapping`.

## Resources

| Logical ID | Created when | Notes |
| --- | --- | --- |
| `ApiCertificate` | Always | ACM certificate for the subdomain, DNS-validated |
| `ApiGatewayRestApi` | `IsCiBuild` | Regional REST API, named `<stack-name>-api-<CiSuffix>` |
| `ApiGatewayResource` | `IsCiBuild` | `/<ResourcePathPart>` |
| `ApiGatewayMethod` | `IsCiBuild` | `GET`, `AuthorizationType: NONE`, `MOCK` integration returning 200 |
| `ApiGatewayDeployment` | `IsCiBuild` | Depends on `ApiGatewayMethod` |
| `ApiGatewayStage` | `IsCiBuild` | Stage named `StageName` |
| `ApiGatewayDomainName` | Always | Regional custom domain, `TLS_1_2` |
| `ApiGatewayBasePathMapping` | `HasBasePathMapping` | CI build: maps the domain root to the CI REST API stage. Non-CI: maps `/<StageName>` to the stage of `RestApiId` |
| `ApiDnsRecord` | Always | A alias record from the subdomain to the regional domain |

## Outputs

- `CustomDomainUrl`: `https://<SubDomainName>.<DomainName>`
- `CustomDomainName`: API Gateway custom domain name
- `RegionalDomainName`: regional domain name the alias record points to
- `CertificateArn`: ACM certificate ARN
- `RestApiId`: REST API ID (`IsCiBuild` only)

## CI Pipeline

`.github/workflows/ci.yaml` (name: "CI Build Workflow"):

**Triggered on:**

- Manual `workflow_dispatch`
- Pushes to `main`, `feature/**`, and `bug/**` that change `cloudformation/**` or the workflow file
- Pull requests to `main` that change `cloudformation/**`

**Jobs:**

1. `load-config`: reads `cloudformation/stack-config.json` for the stack name, template file, and parameter file.
2. `ci-build`: calls the reusable workflow `subhamay-bhattacharyya-gha/cfn-ci-build-reusable-wf` with the `ci` environment and the values from step 1.
3. `generate-changelog` (main only): generates `CHANGELOG.md` with git-cliff.
4. `create-release` (main only): creates the GitHub release.

**Permissions:** `id-token: write` for AWS OIDC, plus `contents: write` and `actions: write`.

## Validation and Deployment

Lint and validate locally:

```bash
cfn-lint cloudformation/template.yaml
aws cloudformation validate-template --template-body file://cloudformation/template.yaml
```

Non-CI deployment (domain and certificate, optional existing API):

```bash
aws cloudformation deploy \
  --template-file cloudformation/template.yaml \
  --stack-name cfn-api-custom-domain-dev \
  --parameter-overrides DomainName=example.com SubDomainName=api HostedZoneId=Z0123456789EXAMPLE RestApiId=abc123defg \
  --region us-east-1
```

CI build deployment (creates the REST API and mock endpoint):

```bash
aws cloudformation deploy \
  --template-file cloudformation/template.yaml \
  --stack-name cfn-api-custom-domain-ci \
  --parameter-overrides DomainName=example.com SubDomainName=ci-api HostedZoneId=Z0123456789EXAMPLE CiSuffix=ci-123 \
  --region us-east-1
```

The certificate must be in the same region as the API. The stack waits for DNS validation, so the hosted zone must be public and must be the parent zone of the subdomain.

## Resource Metadata

Each resource in `cloudformation/template.yaml` carries `Metadata.com.aws.cloudformation.Context` with `why`, optional `must` constraints, and `trust`. Keep this block up to date when resources change, and add it to any new architecture-relevant resource. `cfn-lint` reports resources that lack it.

## When Modifying the Template

1. Edit `cloudformation/template.yaml`.
2. If parameters change, update `cloudformation/parameters.json` and the parameter table in this file and in `README.md`.
3. If resources or outputs change, update the tables in this file and in `README.md`.
4. Run `cfn-lint` and `aws cloudformation validate-template`.
5. Use a conventional commit message (`feat:`, `fix:`, `chore:`, `docs:`). `feat:` triggers a minor release and `fix:` a patch release when merged to `main`.

## AWS Credentials

The CI pipeline authenticates with AWS OIDC through the reusable workflow. The `ci` GitHub environment must provide the AWS account, region, and IAM role configuration that the reusable workflow expects, and the IAM role must trust the GitHub OIDC provider.

## Current Branch

`main` is the release branch. Feature work branches from `main` and merges back through a pull request. Branch names follow `{type}/CFN-{issue-number}-{slug}` (for example, `feature/CFN-42-add-encryption`).
