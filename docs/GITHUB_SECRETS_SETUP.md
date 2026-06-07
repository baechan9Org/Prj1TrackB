# GitHub Secrets Configuration Guide

## Required Secrets for Prj1TrackB DevOps Pipeline

### 1. DevHub Authentication

**Secret Name**: `DEVHUB_AUTH_URL`

Steps to generate:
```bash
# Display the DevHub auth URL
sf org auth display --target-org myDevHub --verbose

# Copy the "Sfdx Auth Url" value (it starts with force://)
# The full URL will look like:
# force://PlatformCLI::refreshtoken@orgfarm-edf743f313-dev-ed.develop.my.salesforce.com

# Add it to GitHub:
# 1. Go to: https://github.com/baechan9Org/Prj1TrackB/settings/secrets/actions
# 2. Click "New repository secret"
# 3. Name: DEVHUB_AUTH_URL
# 4. Value: (paste the sfdx-url)
# 5. Click "Add secret"
```

### 2. Staging Org Authentication

**Secret Name**: `STAGING_ORG_AUTH_URL`

If you have a staging org already:
```bash
# Display the Staging org auth URL
sf org auth display --target-org staging-org --verbose

# Copy the "Sfdx Auth Url" value
# Add to GitHub secrets
```

If you don't have a staging org yet, you can:
- Create a sandbox manually in production org
- Or let the pipeline create scratch orgs for testing

### 3. Production Org Authentication

**Secret Name**: `PRODUCTION_ORG_AUTH_URL`

```bash
# Display the Production org auth URL
sf org auth display --target-org production-org --verbose

# Copy the "Sfdx Auth Url" value
# Add to GitHub secrets
```

## Step-by-Step: Add Secrets to GitHub

### Via GitHub Web UI

1. Navigate to repository settings:
   ```
   https://github.com/baechan9Org/Prj1TrackB/settings/secrets/actions
   ```

2. Click **"New repository secret"** button

3. Add each secret:
   - **Name**: DEVHUB_AUTH_URL
   - **Value**: (paste your sfdx-url)
   - Click "Add secret"

4. Repeat for other secrets

### Via GitHub CLI

```bash
# Login to GitHub
gh auth login

# Add DevHub secret
gh secret set DEVHUB_AUTH_URL --body "$(sf org auth display --target-org myDevHub --verbose | grep 'Sfdx Auth Url' | cut -d' ' -f4-)"

# Add Staging secret (if org exists)
gh secret set STAGING_ORG_AUTH_URL --body "$(sf org auth display --target-org staging-org --verbose | grep 'Sfdx Auth Url' | cut -d' ' -f4-)"

# Add Production secret (if org exists)
gh secret set PRODUCTION_ORG_AUTH_URL --body "$(sf org auth display --target-org production-org --verbose | grep 'Sfdx Auth Url' | cut -d' ' -f4-)"

# Verify secrets are added
gh secret list
```

## Extracting SFDX Auth URL

### Method 1: Using Salesforce CLI (Recommended)

```bash
# Display auth URL for an org
sf org auth display --target-org myDevHub --verbose

# Look for "Sfdx Auth Url" in output
# Example:
# Sfdx Auth Url: force://PlatformCLI::refreshtoken@orgfarm-edf743f313-dev-ed.develop.my.salesforce.com
```

### Method 2: Export from Local Storage

```bash
# Find the auth file
ls -la ~/.sf/orgs/

# The file format contains auth info but should be used carefully
# Recommend using Method 1 above for security
```

### Method 3: Create New Connected App

If you want more secure token management:

1. In Salesforce (myDevHub):
   - Go to Setup → Apps & Objects → Connected Apps → New
   - Name: "GitHub CI/CD"
   - Callback URL: `https://github.com/login/oauth/authorize`
   - OAuth Scopes: 
     - Access and manage your data (api)
     - Perform all operations (full)
     - Provide access to your Pardot data (pardot_api)
   - Save → Use Consumer Key & Secret
   - Create an auth URL with Consumer Key/Secret

2. Use the Consumer Key to generate access tokens
3. Store token in GitHub Secrets

## Validation

After adding secrets, you can validate by:

```bash
# Run a test deployment
gh workflow run devops-pipeline.yml --ref develop

# Check workflow status
gh run view (run_id)

# Or check GitHub Actions tab in repository
```

## Security Best Practices

1. ✅ **Use Salesforce Connected App tokens** instead of personal credentials when possible
2. ✅ **Rotate tokens regularly** (every 3-6 months)
3. ✅ **Enable branch protection** on main and develop branches
4. ✅ **Require approval** for production deployments
5. ❌ **Never commit auth URLs** to repository
6. ❌ **Never paste secrets** in comments or issues
7. ✅ **Use organization secrets** for shared credentials across multiple repos

## Troubleshooting

### "Device not configured" error

```bash
# Authenticate using a different method
sf org auth web --alias myDevHub --set-default-dev-hub

# Or delete cached auth and re-authenticate
rm -rf ~/.sf/orgs/*
sf org login web --alias myDevHub
```

### "Invalid auth URL" in workflow

- Verify the SFDX Auth URL starts with `force://`
- Check it contains `@` separator and org instance URL
- Make sure it's not truncated in GitHub Secrets

### GitHub Actions failing to authenticate

1. Check secrets are added correctly:
   ```bash
   gh secret list -R baechan9Org/Prj1TrackB
   ```

2. Verify org is still connected:
   ```bash
   sf org list
   sf org display --target-org myDevHub
   ```

3. Refresh the auth:
   ```bash
   sf org logout --target-org myDevHub --no-prompt
   sf org auth web --alias myDevHub --set-default-dev-hub
   ```

## Reference

- [Salesforce CLI Auth Documentation](https://developer.salesforce.com/docs/atlas.en-us.sfdx_cli_reference.meta/sfdx_cli_reference/cli_reference_org_auth.htm)
- [GitHub Actions Secrets](https://docs.github.com/en/actions/security-guides/encrypted-secrets)
- [DevOps Pipeline Documentation](https://developer.salesforce.com/docs/atlas.en-us.sfdx_dev.meta/sfdx_dev/devops_projects.htm)
