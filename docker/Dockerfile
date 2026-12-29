# syntax=docker/dockerfile:1
# https://docs.docker.com/engine/reference/builder/

ARG ARGOCD_VERSION="v3.4.19"
FROM quay.io/argoproj/argocd:${ARGOCD_VERSION} AS upstream

# The distribution's Git HTTPS transport and the curl command use different
# TLS libraries. Build Git against the OpenSSL variant of libcurl, keeping
# its default group negotiation so it works with both kinds of server.
FROM upstream AS git-build
USER root
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        build-essential gettext libarchive-tools libcurl4-openssl-dev libexpat1-dev \
        libpcre2-dev libssl-dev zlib1g-dev \
    && rm -rf /var/lib/apt/lists/*

ARG GIT_VERSION=2.56.1
ADD --unpack=true --checksum=sha256:f0b0bf89264b9bd2e1c640363e7529643989da76281600473c50745cd34a607f \
    https://www.kernel.org/pub/software/scm/git/git-${GIT_VERSION}.tar.xz /build/
WORKDIR /build/git-${GIT_VERSION}
RUN --network=none make -j4 prefix=/usr gitexecdir=lib/git-core sysconfdir=/etc \
        CFLAGS="$(dpkg-buildflags --get CFLAGS) $(dpkg-buildflags --get CPPFLAGS)" \
        LDFLAGS="$(dpkg-buildflags --get LDFLAGS)" \
        USE_LIBPCRE2=YesPlease NO_TCLTK=YesPlease NO_RUST=YesPlease \
        INSTALL_SYMLINKS=YesPlease INSTALL_STRIP=-s TAR=bsdtar DESTDIR=/git-root install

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
        curl libcurl4t64 libexpat1 libpcre2-8-0 perl unzip python3 python3-pip python3-yaml \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*

COPY --from=git-build /git-root/usr/ /usr/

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
