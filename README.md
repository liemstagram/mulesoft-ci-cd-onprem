# MuleSoft CI/CD — On-Premise Deployment

[![DEV Deploy](https://github.com/liemstagram/mulesoft-ci-cd-onprem/actions/workflows/dev-deploy.yml/badge.svg)](https://github.com/liemstagram/mulesoft-ci-cd-onprem/actions/workflows/dev-deploy.yml)
[![TEST Deploy](https://github.com/liemstagram/mulesoft-ci-cd-onprem/actions/workflows/test-deploy.yml/badge.svg)](https://github.com/liemstagram/mulesoft-ci-cd-onprem/actions/workflows/test-deploy.yml)
[![PROD Deploy](https://github.com/liemstagram/mulesoft-ci-cd-onprem/actions/workflows/prod-deploy.yml/badge.svg)](https://github.com/liemstagram/mulesoft-ci-cd-onprem/actions/workflows/prod-deploy.yml)

GitHub Actions CI/CD pipeline for deploying MuleSoft applications to on-premise Mule Runtime servers via Anypoint Runtime Manager (ARM). Supports automated deployment to DEV, TEST, and PROD using Connected App authentication.

## Prerequisites

- **Mule Runtime 4.9.7** installed and registered in Anypoint Runtime Manager
- **Java 17** on all on-premise servers (Java 21 is not supported by HTTP Connector 1.10.0)
- An **Anypoint Platform Connected App** with the following scopes:
  - `Exchange Contributor`
  - `Runtime Manager`
- **GitHub Secrets** configured in your repository:
  - `CONNECTED_APP_CLIENT_ID`
  - `CONNECTED_APP_CLIENT_SECRET`

## Project Structure

```
mulesoft-cicd-onprem/
├── .github/
│   └── workflows/
│       ├── dev-deploy.yml       # Push to dev  → deploys to mac-dev
│       ├── test-deploy.yml      # PR to test   → deploys to mac-test
│       └── prod-deploy.yml      # PR to main   → deploys to mac-prod
├── exchange-docs/
│   └── home.md                  # Anypoint Exchange documentation
├── src/
│   ├── main/
│   │   ├── mule/                # Mule application flows
│   │   └── resources/           # Properties and configuration files
│   └── test/
│       └── munit/               # MUnit test cases
├── mule-artifact.json           # Mule artifact metadata
├── pom.xml                      # Maven build and deployment configuration
└── README.md
```

> **Note**: `src/` is created by Anypoint Studio when you add your first Mule flow. The repository ships without it as a CI/CD scaffold.

## Environment Setup

### 1. Register On-Premise Servers in ARM

Each target server must be registered and healthy in Anypoint Runtime Manager before deployment:

| ARM Server Name | Environment |
|----------------|-------------|
| `mac-dev` | DEV |
| `mac-test` | TEST |
| `mac-prod` | PROD |

### 2. Configure Java 17 on Each Server

The HTTP Connector (v1.10.0) supports Java [1.8, 11, 17] but **not Java 21**.

```bash
# Edit Mule's JVM configuration
sudo nano $MULE_HOME/conf/wrapper.conf

# Set the Java 17 binary path
wrapper.java.command=/path/to/java17/bin/java

# Restart Mule
sudo systemctl restart mule
```

### 3. Create a Connected App

1. Log in to Anypoint Platform → **Access Management → Connected Apps**
2. Create a new Connected App (Credentials type: **Client Credentials**)
3. Assign scopes: `Exchange Contributor`, `Runtime Manager`
4. Save the Client ID and Client Secret

### 4. Add GitHub Secrets

In your repository: **Settings → Secrets and variables → Actions → New repository secret**

| Secret | Description |
|--------|-------------|
| `CONNECTED_APP_CLIENT_ID` | Connected App Client ID |
| `CONNECTED_APP_CLIENT_SECRET` | Connected App Client Secret |

### 5. Configure GitHub Environments (Optional but Recommended)

Under **Settings → Environments**, create three environments:

| Environment | Protection |
|-------------|-----------|
| `development` | None |
| `test` | Required reviewers |
| `production` | Required reviewers + deployment branch `main` only |

## Branching Strategy

```
main          ← Production releases (PR from test)
└── test      ← Test/UAT (PR from dev)
    └── dev   ← Integration (push directly)
        └── feature/*  ← Feature development
```

| Branch | Trigger | Target | Approval |
|--------|---------|--------|----------|
| `dev` | Push | `mac-dev` | None |
| `test` | Pull Request | `mac-test` | Recommended |
| `main` | Pull Request | `mac-prod` | Required |

## Local Development

```bash
# Compile only
mvn clean compile

# Run MUnit tests
mvn test

# Package into deployable JAR
mvn package

# Deploy locally to a specific environment
mvn deploy -DmuleDeploy \
  -Denvironment=DEV \
  -Dclient.id=<your-client-id> \
  -Dclient.secret=<your-client-secret>
```

## Maven Configuration

### Environment Profiles (`pom.xml`)

| Profile | `-Denvironment` | Application Name | ARM Target |
|---------|----------------|-----------------|-----------|
| `dev` | `DEV` | `mulesoft-cicd-onprem-dev` | `mac-dev` |
| `test` | `TEST` | `mulesoft-cicd-onprem-test` | `mac-test` |
| `prod` | `PROD` | `mulesoft-cicd-onprem` | `mac-prod` |

### Key Versions

| Component | Version |
|-----------|---------|
| Mule Runtime | 4.9.7 |
| Java | 17 |
| HTTP Connector | 1.10.0 |
| Sockets Connector | 1.2.4 |
| Mule Maven Plugin | 4.1.1 |

### Authentication in `settings.xml`

Credentials are passed as Maven system properties and interpolated into `settings.xml` at deploy time — no secrets are written to disk:

```xml
<server>
  <id>Repository</id>
  <username>~~~Client~~~</username>
  <password>${client.id}~?~${client.secret}</password>
</server>
```

## Troubleshooting

### Java Version Error
```
JavaVersionNotSupportedByExtensionException: Extension 'HTTP' does not support Java 21
```
**Fix**: Configure the on-premise server to use Java 17 (see [Environment Setup](#2-configure-java-17-on-each-server)).

### 401 Unauthorized
```
401 Unauthorized: Missing credentials
```
**Fix**: Verify `CONNECTED_APP_CLIENT_ID` and `CONNECTED_APP_CLIENT_SECRET` secrets are set correctly and the Connected App has the required scopes.

### Server Not Found
```
Server not found or offline
```
**Fix**: Verify the server (`mac-dev`, `mac-test`, or `mac-prod`) is registered, online, and healthy in Anypoint Runtime Manager.

### Dependency Resolution Failure
```
Could not resolve artifact
```
**Fix**: Confirm the Anypoint Exchange repository is accessible and the Connected App has the `Exchange Contributor` scope.

## Security Notes

- All credentials are stored as GitHub Secrets — never commit them to the repository
- `settings.xml` uses Maven property interpolation (`${client.id}`) so secrets are only present in memory during the Maven process
- GitHub environment protection rules provide an additional approval gate before production deployments
- Rotate Connected App credentials periodically via Anypoint Platform → Access Management

## References

- [MuleSoft On-Premises Deployment](https://docs.mulesoft.com/mule-runtime/4.4/deploy-on-premises)
- [Mule Maven Plugin](https://docs.mulesoft.com/mule-runtime/4.4/mmp-concept)
- [Anypoint Connected Apps](https://docs.mulesoft.com/access-management/connected-apps-overview)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)

## License

This project is intended as an internal CI/CD template. Refer to your organization's licensing policy for distribution and reuse terms.
