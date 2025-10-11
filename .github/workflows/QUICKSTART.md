# Quick Start Guide

## Enable GitHub Actions

1. **Push this repository to GitHub** (if not already done)
   ```bash
   git add .github/
   git commit -m "Add GitHub Actions workflow for Docker builds"
   git push origin main
   ```

2. **Configure Docker Hub (Optional)**
   
   If you want to push to Docker Hub:
   ```bash
   # Go to: https://github.com/YOUR_USERNAME/YOUR_REPO/settings/secrets/actions
   # Click "New repository secret"
   # Add:
   #   Name: DOCKERHUB_USERNAME
   #   Value: jonxly (or your Docker Hub username)
   #
   #   Name: DOCKERHUB_TOKEN  
   #   Value: your_docker_hub_token
   ```

3. **Trigger Your First Build**
   
   Option A - Push to main:
   ```bash
   git push origin main
   ```
   
   Option B - Create a release tag:
   ```bash
   git tag -a v1.0.0 -m "First release"
   git push origin v1.0.0
   ```

4. **Monitor the Build**
   
   Go to: `https://github.com/YOUR_USERNAME/YOUR_REPO/actions`

## What Happens Next?

The workflow will:
1. ✅ Check out your code
2. ✅ Build Docker image with Chainguard base (multi-arch)
3. ✅ Scan for vulnerabilities (fails if critical/high found)
4. ✅ Push to GitHub Container Registry (ghcr.io)
5. ✅ Push to Docker Hub (if configured)
6. ✅ Generate SBOM and attestations
7. ✅ Upload security scan results

## Using Your Published Images

### From GitHub Container Registry (free, no setup needed)
```bash
# Pull the image
docker pull ghcr.io/YOUR_USERNAME/todo-list-app:cg

# Run it
docker compose -f - <<EOF
services:
  app:
    image: ghcr.io/YOUR_USERNAME/todo-list-app:cg
    ports:
      - "3000:3000"
    environment:
      MYSQL_HOST: mysql
      MYSQL_USER: root
      MYSQL_PASSWORD: secret
      MYSQL_DB: todos
  mysql:
    image: cgr.dev/chainguard/mariadb:latest
    environment:
      MYSQL_ROOT_PASSWORD: secret
      MYSQL_DATABASE: todos
    volumes:
      - mysql-data:/var/lib/mysql
volumes:
  mysql-data:
EOF
```

### From Docker Hub (if configured)
```bash
docker pull jonxly/todo-list-app:cg
```

## Verify Image Security

### Check for vulnerabilities
```bash
docker scout cves ghcr.io/YOUR_USERNAME/todo-list-app:cg
```

Expected output:
```
vulnerabilities │    0C     0H     0M     0L
```

### View SBOM
```bash
# Download SBOM artifact from GitHub Actions run
# Or generate locally:
docker scout sbom ghcr.io/YOUR_USERNAME/todo-list-app:cg
```

### Verify attestation
```bash
gh attestation verify oci://ghcr.io/YOUR_USERNAME/todo-list-app:cg
```

## Release Process

### Patch Release (v1.0.0 → v1.0.1)
```bash
git tag -a v1.0.1 -m "Bug fixes"
git push origin v1.0.1
```

### Minor Release (v1.0.0 → v1.1.0)
```bash
git tag -a v1.1.0 -m "New features"
git push origin v1.1.0
```

### Major Release (v1.0.0 → v2.0.0)
```bash
git tag -a v2.0.0 -m "Breaking changes"
git push origin v2.0.0
```

Each release automatically creates:
- `v2.0.0` (full version)
- `v2.0` (minor version)
- `v2` (major version)
- `latest` (if on main branch)
- `cg` (Chainguard variant)

## Badges for README

Add these to your main README.md:

```markdown
[![Docker Build](https://github.com/YOUR_USERNAME/todo-list-app/actions/workflows/docker-build-push.yml/badge.svg)](https://github.com/YOUR_USERNAME/todo-list-app/actions/workflows/docker-build-push.yml)
[![Security Scan](https://img.shields.io/badge/security-scanned-brightgreen)](https://github.com/YOUR_USERNAME/todo-list-app/security/code-scanning)
```

## Troubleshooting

### Build fails on push
1. Check Actions tab for error logs
2. Verify workflow syntax: `yamllint .github/workflows/docker-build-push.yml`
3. Check if base images are accessible

### Cannot push to Docker Hub
1. Verify secrets are set: Settings → Secrets → Actions
2. Check token has write permissions
3. Verify username is correct

### CVE scan fails
1. Review scan output in Actions log
2. Update package.json dependencies
3. Rebuild: `npm audit fix`
4. Re-run workflow

### Image not visible in ghcr.io
1. Check workflow completed successfully
2. Verify package visibility: Settings → Packages
3. Make package public if needed

## Next Steps

1. ✅ Set up branch protection rules
2. ✅ Require status checks before merging
3. ✅ Enable Dependabot for dependency updates
4. ✅ Configure automatic security updates
5. ✅ Add PR templates


