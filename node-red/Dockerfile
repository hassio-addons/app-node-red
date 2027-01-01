ARG BUILD_FROM=ghcr.io/hassio-addons/base:22.1.0
# hadolint ignore=DL3006
FROM ${BUILD_FROM}

# Copy Node-RED package.json, with its lock file and the npm settings
COPY package.json package-lock.json .npmrc /opt/

# Set workdir
WORKDIR /opt

# Set shell
SHELL ["/bin/bash", "-o", "pipefail", "-c"]

# Setup base
#
# The lock file decides what gets installed, and "npm audit signatures" fails
# the build when a registry signature or attestation does not check out.
#
# The npm settings are for this build only. They are removed afterwards, so they
# do not get in the way of packages users install themselves.
RUN \
    apk add --no-cache --virtual .build-dependencies \
        build-base=0.5-r4 \
        linux-headers=7.2.1-r0 \
        py3-pip=26.2.1-r1 \
        python3-dev=3.14.11-r0 \
    \
    && apk add --no-cache \
        git=2.56.1-r0 \
        icu-data-full=78.3-r0 \
        nginx=1.30.9-r0 \
        nodejs=26.15.1-r0 \
        npm=12.2.3-r0 \
        openssh-client-default=10.6_p2-r0 \
        patch=2.8.1-r0 \
    \
    && npm ci \
        --no-audit \
        --no-fund \
        --no-update-notifier \
        --omit=dev \
    && npm audit signatures \
    && npm_config_build_from_source=true \
        npm rebuild @serialport/bindings-cpp \
    \
    && npm cache clear --force \
    \
    && echo -e "StrictHostKeyChecking no" >> /etc/ssh/ssh_config \
    \
    && apk del --no-cache --purge .build-dependencies \
    && rm -fr \
        /etc/nginx \
        /opt/.npmrc \
        /root/.cache \
        /root/.npm \
        /root/.nrpmrc \
        /tmp/*

# Copy root filesystem
COPY rootfs /

# Health check
HEALTHCHECK --start-period=10m \
    CMD curl --fail http://127.0.0.1:46836 || exit 1

# Build arguments
ARG BUILD_ARCH
ARG BUILD_DATE
ARG BUILD_DESCRIPTION
ARG BUILD_NAME
ARG BUILD_REF
ARG BUILD_REPOSITORY
ARG BUILD_VERSION

# Labels
LABEL \
    io.hass.name="${BUILD_NAME}" \
    io.hass.description="${BUILD_DESCRIPTION}" \
    io.hass.arch="${BUILD_ARCH}" \
    io.hass.type="addon" \
    io.hass.version=${BUILD_VERSION} \
    maintainer="Franck Nijhof <opensource@frenck.dev>" \
    org.opencontainers.image.title="${BUILD_NAME}" \
    org.opencontainers.image.description="${BUILD_DESCRIPTION}" \
    org.opencontainers.image.vendor="Home Assistant Community Apps" \
    org.opencontainers.image.authors="Franck Nijhof <opensource@frenck.dev>" \
    org.opencontainers.image.licenses="MIT" \
    org.opencontainers.image.url="https://frenck.dev/home-assistant-apps" \
    org.opencontainers.image.source="https://github.com/${BUILD_REPOSITORY}" \
    org.opencontainers.image.documentation="https://github.com/${BUILD_REPOSITORY}/blob/main/README.md" \
    org.opencontainers.image.created=${BUILD_DATE} \
    org.opencontainers.image.revision=${BUILD_REF} \
    org.opencontainers.image.version=${BUILD_VERSION}
