# utils-image

Ubuntu-based utility container image published to GitHub Container Registry (`ghcr.io/davidkarlsen/utils-image`) for `linux/amd64`.

## Usage

```bash
docker run --rm -it ghcr.io/davidkarlsen/utils-image:main
```

Images are built and attested by GitHub Actions on pushes to `main` and git tags, and published with branch, tag, and commit SHA tags.

## Included tools

- **Azure**: `az` (Azure CLI), `azcopy`
- **Kubernetes / OpenShift**: `kubectl`, `oc`, `helm`
- **Data / scripting**: `jq`, `yq`, `curl`, `rsync`
- **Crypto / auth**: `gnupg`, `easy-rsa`, `keyutils`, `ca-certificates`
