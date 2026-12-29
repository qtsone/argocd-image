# syntax=docker/dockerfile:1
ARG ARGOCD_VERSION="v3.4.19"
FROM quay.io/argoproj/argocd:${ARGOCD_VERSION} AS upstream

# Install the published Git package and its locked HTTPS dependencies.
# Keep the package manager and its cache out of the runtime.
FROM upstream AS git-package
USER root
WORKDIR /build
ADD --unpack=true --checksum=sha256:2faaf2ca717f18a97600f3801a168ac8d8de44f0190e529937e0b917b874f132 \
    https://github.com/jdx/mise/releases/download/v2026.12.21/mise-v2026.12.21-linux-x64.tar.gz /build/
COPY docker/mise.toml docker/mise.lock ./
RUN MISE_DATA_DIR=/opt/mise MISE_TRUSTED_CONFIG_PATHS=/build ./mise/bin/mise install --locked
# Keep Argo CD's Git policy and the operating system's trust store.
RUN --network=none set -eu; \
    git_dir=/opt/mise/installs/conda-git/2.56.1; \
    chmod -R go-w "$git_dir"; \
    ln -sf /etc/gitconfig "$git_dir/etc/gitconfig"; \
    ln -sf /etc/ssl/certs/ca-certificates.crt "$git_dir/ssl/cacert.pem"

FROM upstream

ARG YQ_VERSION="v4.53.2"
ARG JQ_VERSION="1.8.1"
ARG VAULT_VERSION="2.0.1"
ARG VAULT_PLUGIN_VERSION="1.18.1"

ENV YQ_BINARY="https://github.com/mikefarah/yq/releases/download/${YQ_VERSION}/yq_linux_amd64"
ENV JQ_BINARY="https://github.com/stedolan/jq/releases/download/jq-${JQ_VERSION}/jq-linux64"

ENV VAULT_TARBALL="https://releases.hashicorp.com/vault/${VAULT_VERSION}/vault_${VAULT_VERSION}_linux_amd64.zip"
ENV VAULT_TARBALL_SHASUM="https://releases.hashicorp.com/vault/${VAULT_VERSION}/vault_${VAULT_VERSION}_SHA256SUMS"
ENV VAULT_PLUGIN_BINARY=https://github.com/argoproj-labs/argocd-vault-plugin/releases/download/v${VAULT_PLUGIN_VERSION}/argocd-vault-plugin_${VAULT_PLUGIN_VERSION}_linux_amd64

# Switch to root for the ability to perform install
USER root

# Install tools needed for your repo-server to retrieve & decrypt secrets, render manifests
# (e.g. curl, awscli, gpg, sops)
# python3-yaml is installed from apt rather than pip because the base image is
# PEP 668 externally-managed; the organisation CMP plugin imports it.
RUN apt-get update \
    && apt-get remove -y git git-man \
    && apt-get install -y --no-install-recommends \
        curl unzip python3 python3-pip python3-yaml \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*

COPY --from=git-package /opt/mise/installs/conda-git/ /opt/mise/installs/conda-git/
RUN --network=none set -eu; \
    for cmd in git git-shell git-receive-pack git-upload-archive git-upload-pack; do \
        ln -s "/opt/mise/installs/conda-git/2.56.1/bin/$cmd" "/usr/bin/$cmd"; \
    done; \
    test "$(git config --system --get safe.bareRepository)" = explicit; \
    test "$(git config --system --get filter.lfs.required)" = true; \
    git lfs version

RUN echo "Configure YQ" \
  && export FILE_NAME="yq" \
  && curl -L --fail ${YQ_BINARY} -o /usr/local/bin/${FILE_NAME} \
  && chmod a+x /usr/local/bin/${FILE_NAME}

RUN echo "Configure JQ" \
  && export FILE_NAME="jq" \
  && curl -L --fail ${JQ_BINARY} -o /usr/local/bin/${FILE_NAME} \
  && chmod a+x /usr/local/bin/${FILE_NAME}

RUN echo "Installing Vault" \
  && cd /tmp \
  && export FILE_NAME=$(basename ${VAULT_TARBALL}) \
  && curl -L --fail ${VAULT_TARBALL} -o ${FILE_NAME} \
  && curl -L --fail ${VAULT_TARBALL_SHASUM} | grep ${FILE_NAME} > ${FILE_NAME}.sha \
  && sha256sum -c ${FILE_NAME}.sha \
  && unzip ${FILE_NAME} -d /usr/bin/ \
  && rm -f ${FILE_NAME}*

RUN echo "Configure Vault Plugin" \
  && export FILE_NAME="argocd-vault-plugin" \
  && curl -L --fail ${VAULT_PLUGIN_BINARY} -o /usr/local/bin/${FILE_NAME} \
  && chmod a+x /usr/local/bin/${FILE_NAME}

# Switch back to non-root user
USER 999
