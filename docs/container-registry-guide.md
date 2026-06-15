# Working with the Container Registry

## About the Container Registry

The GitHub Container Registry (GHCR) is a service under GitHub Packages that allows you to store, manage, and distribute OCI-compliant container images, such as Docker images, right within the GitHub ecosystem. Images are hosted at `ghcr.io` and provide seamless integration with repositories and workflows, with options for both public and private images.

## Key Features

- **Native Integration**: Stores container images associated with your GitHub account, repositories, or organizations.
- **Permissions**: Supports either inheriting permissions from repositories or setting granular controls at the image/package level.
- **Authentication**: Utilizes GitHub Personal Access Tokens (PATs) or the built-in `GITHUB_TOKEN` for workflow automation.
- **No Rate Limits**: Unlike Docker Hub, GHCR does not limit image pulls, making it ideal for CI/CD pipelines.
- **Public/Private Images**: Enables both private and anonymous (public) access to images.

## Supported Formats

- Docker Image Manifest V2, Schema 2
- Open Container Initiative (OCI) specifications
- Supports foreign layers (e.g., Windows images)

## Authentication

### With Personal Access Token

1. Generate a PAT with `write:packages` and/or `read:packages` scopes from [Developer Settings](https://github.com/settings/tokens).
2. Authenticate Docker:

```bash
docker login ghcr.io -u YOUR_GITHUB_USERNAME -p YOUR_TOKEN
```

### With GitHub Actions

Use the provided `GITHUB_TOKEN` secret inside workflows to publish and pull images securely. This automatically handles permissions if your workflow and repository are properly set up.

## Building and Pushing Images

### Manual Push

```bash
docker build -t ghcr.io/<OWNER>/<IMAGE_NAME>:<TAG> .
docker push ghcr.io/<OWNER>/<IMAGE_NAME>:<TAG>
```

- Replace `<OWNER>` with your GitHub username or organization.
- Images can be managed in the "Packages" tab of your profile or repository.

### Automated Push (GitHub Actions)

Utilize workflow templates like "Publish Docker Container" to automate building and pushing images on code changes or releases.

## Pulling Images

You can pull images by:

- **Digest**: Reference a specific image version by its SHA digest
- **By name**: Pull the latest version of an image
- **By name and version**: Pull a specific tagged version
- **By latest**: Pull the most recent version

Example:

```bash
docker pull ghcr.io/<OWNER>/<IMAGE_NAME>:latest
```

## Image Labeling

Add metadata to your images with annotation keys:

- `org.opencontainers.image.source` - Link to the source repository
- `org.opencontainers.image.description` - Description of the image
- `org.opencontainers.image.licenses` - License information

Configure via Docker `LABEL` instructions in your Dockerfile:

```dockerfile
LABEL org.opencontainers.image.source=https://github.com/OWNER/REPO
LABEL org.opencontainers.image.description="My image description"
LABEL org.opencontainers.image.licenses=MIT
```

## Repository Connection

Link packages to repositories for automatic permission inheritance:

- Recommended: Add `org.opencontainers.image.source` label for automatic linking
- Enables synchronized access control between your repository and container image

## Managing Permissions

Images can inherit permissions from the repository, or you can independently manage permissions at the package level for more granular security control:

- For private images, only users or workflows with designated access can pull or push.
- Set different permission levels for different users or teams.

## Usage Scenarios

- **CI/CD Integration**: Store and deploy images as part of automated build/deploy pipelines.
- **Multi-team Collaboration**: Share standardized base images across teams with granular permission settings.
- **Open Source Distribution**: Host public images with no download limitations.

## Resources

- [Official GitHub Docs on Container Registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry)
- [GitHub Packages Documentation](https://docs.github.com/en/packages)
