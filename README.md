# Action Stars Build Workflows for GitHub Actions

![GitHub Release (latest SemVer)](https://img.shields.io/github/v/release/action-stars/build-workflows?sort=semver)
![Validate](https://github.com/action-stars/build-workflows/actions/workflows/_validate.yaml/badge.svg?branch=main)

This repository contains a collection of GitHub Actions workflows for building and testing various types of projects. The workflows are designed to be used as-is or as a starting point for your own projects.

The following GitHub Actions workflows are provided by this repository:

- [Build OCI Image](#build-oci-image-build-oci-imageyaml)

## Build OCI Image (_build-oci-image.yaml_)

This workflow builds a Docker image and pushes it to an OCI registry.

### Usage

```yaml
jobs:
  workflow:
    name: Workflow
    uses: action-stars/build-workflows/.github/workflows/build-oci-image.yaml@<COMMIT_SHA> # <VERSION>
    permissions:
      artifact-metadata: write
      attestations: write
      contents: write
      id-token: write
      packages: write
      security-events: write
    with:
      name: <IMAGE_NAME>
      repository: <REPOSITORY>
      dockerfile: ./Dockerfile
```

<!-- actdocs:start:build-oci-image -->
### Inputs

| Name | Description | Type | Default | Required |
| :--- | :---------- | :--- | :------ | :------: |
| dockerfile | Path to the Dockerfile to build. | `string` | n/a | yes |
| name | Name of the image to build. | `string` | n/a | yes |
| repository | The GHCR repository to build the image in. | `string` | n/a | yes |
| annotations | Annotations to apply to the manifest image; as multi-line values in the format `<key>=<value>`. | `string` | `` | no |
| artifacts_pattern | Pattern to match artifacts that should be downloaded to be used for image building. The path where these artifacts are downloaded to is available in the `WORKFLOW_ARTIFACTS` build argument. | `string` | `` | no |
| context | Path to the context to build the image in. | `string` | `.` | no |
| labels | Labels to apply to the image; as multi-line values in the format `<key>=<value>`. | `string` | `` | no |
| platforms | Platforms to build the image for; as comma separated values. | `string` | `linux/amd64,linux/arm64` | no |
| push_image | Whether to push the image to the registry. | `boolean` | `true` | no |
| push_sarif | Whether to push the SARIF files for GitHub Security. | `boolean` | `true` | no |
| push_sbom | Whether to push the SBOM to the GitHub dependency submission. | `boolean` | `true` | no |
| scan_image | Whether to scan the image with Grype. | `boolean` | `true` | no |
| tags | Tags to apply to the image; as comma separated values. If no tags are provided then a tag will be created from the Git short SHA. | `string` | `` | no |

### Outputs

| Name | Description |
| :--- | :---------- |
| digest | Digest of the manifest image created. |
| image | Full name of the manifest image created. |
| platform_digests | Digests of the images created for each platform. |
| tags | Tags applied to the manifest image created. |

### Permissions

| Scope | Access |
| :--- | :---- |
| artifact-metadata | write |
| attestations | write |
| contents | write |
| id-token | write |
| packages | write |
| security-events | write |

<!-- actdocs:end:build-oci-image -->
