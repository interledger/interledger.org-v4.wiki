# Environments

We have three main environments: **local**, **staging**, and **production**.

For detailed infrastructure documentation, deployment procedures, and backup/restore operations, see the main repository's documentation:
- **[CI/CD README](https://github.com/interledger/interledger.org-v4/blob/main/ci/README.md)** - Deployment workflows and operations
- **[Infrastructure README](https://github.com/interledger/interledger.org-v4/blob/main/ci/deploy/README.md)** - Complete GCP architecture details

## Local

The local environment uses Docker Compose to provide a complete Drupal development stack on your machine:
- **Apache + PHP**: Drupal running in a container
- **MySQL**: Local database container
- **Makefile**: Convenient commands for common tasks

**Documentation**: See the [Local Development README](https://github.com/interledger/interledger.org-v4/blob/main/local/README.md) for setup instructions.

**Quick start**:
```bash
cd local
make up      # Start containers
make shell   # Access Drupal container
```

## Staging

**URL**: https://staging.interledger.org

### Architecture
- **Hosting**: GCP Compute Engine (GCE) VM instance
- **Web Server**: Apache with virtual hosts
- **Database**: Cloud SQL MySQL (separate database: `interledger_staging`)
- **Files**: Stored locally on VM at `/var/www/staging/web/sites/default/files/`
- **Load Balancer**: GCP External HTTPS Load Balancer with Cloud CDN

### Deployment
Staging deploys **automatically** on every merge to `main` via GitHub Actions:
1. Code is synced to the VM via rsync
2. Environment-specific configs are deployed (settings.php, .htaccess, robots.txt)
3. Composer dependencies are installed
4. Drupal cache is rebuilt
5. File permissions are set

**Workflow**: [rebuild-staging.yaml](https://github.com/interledger/interledger.org-v4/blob/main/.github/workflows/rebuild-staging.yaml)

### Manual Deployment
```bash
cd ci
make deploy ENV=staging RUN=manual-$(date +%Y%m%d)
```

## Production

**URL**: https://interledger.org

### Architecture
- **Hosting**: Same GCE VM as staging (different Apache vhost)
- **Web Server**: Apache virtual host routing by hostname
- **Database**: Cloud SQL MySQL (separate database: `interledger_production`)
- **Files**: Stored locally on VM at `/var/www/production/web/sites/default/files/`
- **Load Balancer**: GCP External HTTPS Load Balancer with Cloud CDN

### Deployment
Production deployments are **manual only** and must be triggered via GitHub Actions UI:
1. Navigate to Actions → "Deploy to Production" workflow
2. Click "Run workflow"
3. Type "DEPLOY" to confirm
4. Deployment process is identical to staging but targets production paths

**Workflow**: [deploy-production.yaml](https://github.com/interledger/interledger.org-v4/blob/main/.github/workflows/deploy-production.yaml)

### Promoting Staging to Production

The typical workflow is to promote a tested staging environment to production using the backup/restore system:

```bash
cd ci

# 1. Backup current production (safety)
make backup ENV=production RUN=pre-promotion-$(date +%Y%m%d)

# 2. Backup staging (this will be promoted)
make backup ENV=staging RUN=promotion-$(date +%Y%m%d)

# 3. Restore staging backup to production
make restore ENV=staging FROM-RUN=promotion-$(date +%Y%m%d) TARGETENV=production

# 4. Deploy code to production via GitHub Actions
# (Navigate to Actions → "Deploy to Production")
```

**⚠️ Important**: When restoring staging to production, the production database content is replaced with staging content. Always backup production first!

## Shared Infrastructure

Both production and staging run on the **same GCE VM instance** (`interledger-org-drupal`):
- Apache virtual hosts route requests based on the `Host` header
- Each environment has its own directory, database, and files
- Both share the same load balancer backend service
- VM has automatic daily disk snapshots (7-day retention)

## Environment Differences

| Feature | Local | Staging | Production |
|---------|-------|---------|------------|
| **URL** | http://localhost:8080 | https://staging.interledger.org | https://interledger.org |
| **Hosting** | Docker | GCE VM (Apache vhost) | GCE VM (Apache vhost) |
| **Database** | MySQL container | Cloud SQL | Cloud SQL |
| **Files** | Docker volume | VM disk | VM disk |
| **Deployment** | Manual (git pull) | Auto (merge to main) | Manual (GitHub Actions) |
| **robots.txt** | N/A | Disallow all | Allow all |
| **SSL** | N/A (HTTP only) | Let's Encrypt (via GCP) | Let's Encrypt (via GCP) |

## Working with Environments

### Access Staging/Production VM

```bash
ssh deployer@34.23.109.31

# Clear staging cache
~/staging-drush.sh cr

# Clear production cache
~/production-drush.sh cr

# Check status
~/staging-drush.sh status
~/production-drush.sh status
```

### View Logs

```bash
# SSH to VM
ssh deployer@34.23.109.31

# Apache error logs
sudo tail -f /var/log/apache2/error.log

# Apache access logs
sudo tail -f /var/log/apache2/access.log
```

### Backups

See the [CI/CD README](https://github.com/interledger/interledger.org-v4/blob/main/ci/README.md) for complete backup and restore documentation.

```bash
cd ci

# Create backup
make backup ENV=production RUN=backup-$(date +%Y%m%d)

# List backups
make list-backups ENV=production

# Restore
make restore ENV=production FROM-RUN=backup-20241203 TARGETENV=production
```