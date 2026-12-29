# Argo CD image

This Linux AMD64 image extends Argo CD with Git, Git LFS, jq, yq, Vault,
the Argo CD Vault Plugin and Python with PyYAML.

## Git over HTTPS

The repository server can list a branch using its Go client and then
invoke Git to fetch the commit. The two clients negotiate TLS independently.
A successful connection check alone cannot confirm that a fetch works.

The image builds one Git installation from a checksum-pinned upstream
archive. Git's HTTPS transport links to Ubuntu's OpenSSL-backed libcurl.
It can negotiate TLS 1.3 with X25519MLKEM768 when the server requires it.
Other servers can negotiate their usual supported groups. The image
preserves the base system Git configuration and runs as UID 999.

## Build and verify

Use Docker Buildx with a current Dockerfile frontend.

```sh
docker buildx build --platform linux/amd64 --load -t argocd-local -f docker/Dockerfile .
docker run --rm --platform linux/amd64 --entrypoint /bin/sh argocd-local -ec '
  id -u
  git --version
  git lfs version
  git config --system --get safe.bareRepository
  ldd "$(git --exec-path)/git-remote-https"
'
```

Check for user 999, Git LFS, the `explicit` bare repository policy and
`libcurl.so` with OpenSSL. Before a rollout, clone and fetch a disposable
repository using the image's default Git. Compare the returned commits with
the expected ones. Check each required server configuration and confirm
that an untrusted certificate is rejected. Verify a fresh manifest render
with the intended repository server and plugin.

When updating Git, verify the upstream release and update `GIT_VERSION`
and the archive checksum together in [docker/Dockerfile](docker/Dockerfile).
Rebuild for Git security updates and for updates to the base image and its
runtime libraries.
