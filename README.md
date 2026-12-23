# CloudFormation Nested Stack Template : API Gateway Custom Domain

<!-- Row 1: Status - Most Important -->
[![Release](https://img.shields.io/github/v/release/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-custom-domain?label=Release)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-custom-domain/releases)&nbsp;[![Release Workflow](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-custom-domain/actions/workflows/ci.yaml/badge.svg)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-custom-domain/actions/workflows/ci.yaml)&nbsp;[![Issues](https://img.shields.io/github/issues/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-custom-domain)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-custom-domain/issues)&nbsp;[![Last Commit](https://img.shields.io/github/last-commit/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-custom-domain)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-custom-domain/commits)

<!-- Row 2: Code Quality -->
[![Top Language](https://img.shields.io/badge/Languages-YAML-blue)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-custom-domain)&nbsp;[![Commits](https://img.shields.io/github/commit-activity/t/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-custom-domain)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-custom-domain/commits)

<!-- Row 3: Tech Stack -->
[![CloudFormation](https://img.shields.io/badge/CloudFormation-IaC-orange?logo=amazonaws&logoColor=white)](https://aws.amazon.com/cloudformation/)&nbsp;[![Built with Claude Code](https://img.shields.io/badge/Built_with-Claude_Code-D97757?logo=anthropic&logoColor=white)](https://claude.ai/)

<!-- Row 4: Repository Info -->
[![Files](https://img.shields.io/github/directory-file-count/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-custom-domain)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-custom-domain)&nbsp;[![Repo Size](https://img.shields.io/github/repo-size/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-custom-domain)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-custom-domain)&nbsp;[![Release Date](https://img.shields.io/github/release-date/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-custom-domain)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-custom-domain/releases)

<!-- Row 5: Custom Metrics -->
[![Custom Endpoint](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/bsubhamay/deb6308082144c94fb5cf29f1d3b5f57/raw/cfn-nested-aws-api-gateway-custom-domain.json)](https://gist.github.com/subhamay-bhattacharyya/deb6308082144c94fb5cf29f1d3b5f57)

---

## Overview

`cloudformation/template.yaml` is a root CloudFormation template that publishes an API Gateway custom domain on a subdomain (`<SubDomainName>.<DomainName>`, for example `api.example.com`). It creates:

- An ACM certificate for the subdomain, validated by DNS in the Route 53 hosted zone.
- A regional API Gateway custom domain name with TLS 1.2.
- A Route 53 A alias record that points the subdomain at the regional domain.
- A base path mapping from the domain root to a REST API stage. The mapping is created when either `CiSuffix` is set or `RestApiId` is provided.

When `CiSuffix` is set (a CI build), the template also creates a regional REST API with a `GET /<ResourcePathPart>` method backed by a `MOCK` integration, plus a deployment and a stage named `StageName`.

## Parameters

| Parameter | Default | Description |
| --- | --- | --- |
| `DomainName` | `aws-projects.site` | Base domain. Must be the name of the Route 53 hosted zone. |
| `SubDomainName` | `api` | Subdomain label. The custom domain is `<SubDomainName>.<DomainName>`. |
| `HostedZoneId` | `Z04971833SSSXE4CFQ3M` | Public Route 53 hosted zone for `DomainName`. |
| `StageName` | `v1` | Stage that the custom domain maps to. |
| `ResourcePathPart` | `health` | Path segment of the mock resource (CI builds only). |
| `CiSuffix` | `""` | Empty for a non-CI deployment. A non-empty value marks a CI build and is appended to the REST API name. |
| `RestApiId` | `""` | Existing REST API to map to the domain. Used only when `CiSuffix` is empty. |

## Outputs

| Output | Description |
| --- | --- |
| `CustomDomainUrl` | HTTPS URL of the custom domain. |
| `CustomDomainName` | API Gateway custom domain name. |
| `RegionalDomainName` | Regional domain name that the alias record points to. |
| `CertificateArn` | ARN of the ACM certificate. |
| `RestApiId` | REST API ID (CI builds only). |

## Deploy

Non-CI deployment (domain and certificate only, with an optional existing API):

```bash
aws cloudformation deploy \
  --template-file cloudformation/template.yaml \
  --stack-name cfn-api-custom-domain-dev \
  --parameter-overrides \
    DomainName=example.com \
    SubDomainName=api \
    HostedZoneId=Z0123456789EXAMPLE \
    RestApiId=abc123defg \
  --region us-east-1
```

CI build (creates the REST API and mock endpoint):

```bash
aws cloudformation deploy \
  --template-file cloudformation/template.yaml \
  --stack-name cfn-api-custom-domain-ci \
  --parameter-overrides \
    DomainName=example.com \
    SubDomainName=ci-api \
    HostedZoneId=Z0123456789EXAMPLE \
    CiSuffix=ci-123 \
  --region us-east-1
```

The certificate must be in the same region as the API. The stack waits for DNS validation, so the hosted zone must be public and must be the parent of the subdomain.

## License

MIT
