# MuleSoft CI/CD — On-Premise Deployment Template

A GitHub Actions CI/CD pipeline template for deploying MuleSoft applications to on-premise Mule Runtime servers via Anypoint Runtime Manager (ARM).

## What This Provides

- Automated deployment to three environments: **DEV**, **TEST**, and **PROD**
- Connected App authentication (no legacy username/password)
- Environment-scoped Maven profiles with on-premise ARM targets
- GitHub environment protection rules for gated production releases

## Deployment Targets

| Environment | Branch Trigger | ARM Server | Approval |
|-------------|---------------|------------|----------|
| DEV | Push to `dev` | `mac-dev` | None |
| TEST | PR to `test` | `mac-test` | Recommended |
| PROD | PR to `main` | `mac-prod` | Required |

## Prerequisites

- Mule Runtime 4.9.7 with Java 17 registered in Anypoint Runtime Manager
- GitHub secrets: `CONNECTED_APP_CLIENT_ID`, `CONNECTED_APP_CLIENT_SECRET`

For full setup instructions, see the [README](../README.md).
