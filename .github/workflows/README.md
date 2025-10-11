# GitHub Actions Workflow Documentation

## Docker Build and Push Workflow

This workflow automatically builds, scans, and publishes your hardened Docker image using Chainguard base images.

### Features

- ✅ **Multi-platform builds** (AMD64 & ARM64)
- ✅ **Vulnerability scanning** with Docker Scout
- ✅ **SBOM generation** for supply chain security
- ✅ **Build provenance** attestation
- ✅ **Dual registry support** (GitHub Container Registry & Docker Hub)
- ✅ **Automated tagging** based on git branches/tags
- ✅ **Security scanning** in PRs

### Triggers

The workflow runs on:
- **Push to main branch** - Builds and pushes with `latest` and `cg` tags
- **Version tags** (e.g., `v1.0.0`) - Creates versioned releases
- **Pull requests** - Builds and scans without pushing, compares to main

### Setup Instructions

#### 1. Configure Docker Hub Secrets (Optional)

If you want to push to Docker Hub, add these secrets to your GitHub repository:

1. Go to your repository → Settings → Secrets and variables → Actions
2. Add the following secrets:
   - `DOCKERHUB_USERNAME` - Your Docker Hub username
   - `DOCKERHUB_TOKEN` - Your Docker Hub access token (create at https://hub.docker.com/settings/security)

#### 2. Enable GitHub Container Registry

No configuration needed! The workflow uses `GITHUB_TOKEN` which is automatically provided.

#### 3. Enable Security Features (Optional)

For security scanning results:
1. Go to Settings → Code security and analysis
2. Enable "Dependency graph"
3. Enable "Code scanning"

### Image Tags

The workflow creates multiple tags automatically:

| Tag Pattern | Description | Example |
|-------------|-------------|---------|
| `latest` | Latest build from main branch | `latest` |
| `cg` | Chainguard-based image (main) | `cg` |
| `v1.2.3` | Semantic version | `v1.2.3` |
| `v1.2` | Major.minor version | `v1.2` |
| `v1` | Major version | `v1` |
| `main-sha123` | Branch + commit SHA | `main-sha123abc` |

### Usage Examples

#### Pull from GitHub Container Registry
```bash
docker pull ghcr.io/jonxly/todo-list-app:cg
```

#### Pull from Docker Hub
```bash
docker pull jonxly/todo-list-app:cg
```

#### Run the container
```bash
docker run -p 3000:3000 \
  -e MYSQL_HOST=mysql \
  -e MYSQL_USER=root \
  -e MYSQL_PASSWORD=secret \
  -e MYSQL_DB=todos \
  ghcr.io/jonxly/todo-list-app:cg
```

### Creating a Release

To create a versioned release:

```bash
git tag -a v1.0.0 -m "Release version 1.0.0"
git push origin v1.0.0
```

This will trigger the workflow and create images tagged as:
- `v1.0.0`
- `v1.0`
- `v1`
- `latest`
- `cg`

### Vulnerability Scanning

The workflow automatically:
1. Scans images for CVEs before pushing
2. Fails the build if critical/high vulnerabilities are found
3. Uploads results to GitHub Security tab (SARIF format)
4. Compares PR images to main branch

### Build Artifacts

Each successful build generates:
- **Docker Image** - Pushed to registries
- **SBOM** (Software Bill of Materials) - Available as artifact
- **Provenance Attestation** - Cryptographically signed build metadata
- **SARIF Report** - Security scan results

### Monitoring Builds

View build status:
- Go to Actions tab in your repository
- Click on "Build and Push Docker Image" workflow
- View individual runs and their logs

### Security Best Practices

This workflow implements:
- ✅ Minimal base images (Chainguard)
- ✅ Multi-stage builds
- ✅ Vulnerability scanning at build time
- ✅ SBOM generation for supply chain visibility
- ✅ Build provenance for reproducibility
- ✅ Signed attestations
- ✅ Security scanning results in GitHub Security tab

### Troubleshooting

**Build fails with authentication error:**
- Verify Docker Hub secrets are set correctly
- Check token permissions

**CVE scan fails:**
- Review the vulnerability report in the build logs
- Update dependencies in `package.json`
- Rebuild and retry

**Multi-platform build is slow:**
- This is normal for ARM64 emulation
- Consider using GitHub-hosted ARM runners for faster builds

### Customization

Edit `.github/workflows/docker-build-push.yml` to:
- Change target platforms
- Modify tagging strategy
- Adjust vulnerability scan settings
- Add additional registries
- Configure build caching


