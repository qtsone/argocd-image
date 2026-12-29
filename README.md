# Argo CD image

This Linux AMD64 image extends Argo CD with Git, Git LFS, jq, yq, Vault,
the Argo CD Vault Plugin and Python with PyYAML.

## Git over HTTPS

The repository server can list a branch using its Go client and then
invoke Git to fetch the commit. The two clients negotiate TLS independently.
A successful connection check alone cannot confirm that a fetch works.

The image uses the [conda-forge Git package](https://github.com/conda-forge/git-feedstock)
with Rust enabled and an OpenSSL-backed libcurl. The default client can
negotiate TLS 1.3 with X25519MLKEM768 when required. Other servers can
negotiate their usual groups.

A build stage uses [mise](https://mise.jdx.dev/dev-tools/backends/conda.html)
to install Git and the exact dependencies in [docker/mise.lock](docker/mise.lock).
Only the installed package tree reaches the runtime. The image exposes Git
at its standard command paths, keeps the base image's Git LFS filters,
bare repository policy and CA bundle, and runs as UID 999.

## Build and verify

Use Docker Buildx with a current Dockerfile frontend.

```sh
docker buildx build --platform linux/amd64 --load -t argocd-local -f docker/Dockerfile .
docker run --rm --platform linux/amd64 --entrypoint /bin/sh argocd-local -ec '
  id -u
  git --version --build-options
  git lfs version
  git config --system --get safe.bareRepository
  git config --system --get filter.lfs.required
  ldd "$(git --exec-path)/git-remote-https"
'
```

Check for user 999, Git LFS, the `explicit` bare repository policy and
`libcurl.so` with OpenSSL. Before a rollout, clone and fetch a disposable
repository using the image's default Git. Compare the returned commits with
the expected ones. Check each required server configuration and confirm
that an untrusted certificate is rejected. Verify a fresh manifest render
with the intended repository server and plugin.

## Update Git

Choose a supported Git package and update [docker/mise.toml](docker/mise.toml)
and the two installation paths in [docker/Dockerfile](docker/Dockerfile).
With mise installed, regenerate the Linux AMD64 lock from the repository root.

```sh
(cd docker && mise lock --platform linux-x64)
```

Check the [locked downloads](https://mise.jdx.dev/dev-tools/mise-lock.html),
package versions and SHA-256 values before rebuilding. To update the
build-stage mise tool, verify the release archive and update its URL and
checksum together. Review Git, its dependencies and the base image for
security updates independently.
