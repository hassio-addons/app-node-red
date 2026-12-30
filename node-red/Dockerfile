ARG BUILD_FROM=ghcr.io/hassio-addons/base:22.0.0
# hadolint ignore=DL3006
FROM ${BUILD_FROM}

# Copy Node-RED package.json
COPY package.json /opt/

# Set workdir
WORKDIR /opt

# Set shell
SHELL ["/bin/bash", "-o", "pipefail", "-c"]

# Use mirrors that are reachable from networks where the Alpine CDN / npm registry
# are slow or blocked. Both can be overridden with --build-arg.
ARG ALPINE_MIRROR=https://mirrors.aliyun.com/alpine
ARG NPM_REGISTRY=https://registry.npmmirror.com

# The base image pins its apk packages in /etc/apk/world (e.g. musl=1.2.6-r7).
# Alpine 3.25 is a rolling repository: while the base image was built, packages
# such as musl-dev moved to 1.2.6-r9 and now require musl=1.2.6-r9. Keeping the
# base pins makes apk unable to select packages on a locally built image, so drop
# the version constraints and bring the base system in sync with the repository
# before adding anything else. For the same reason the packages below are not
# pinned to exact revisions.
# Setup base
RUN \
    sed -i "s|https://dl-cdn.alpinelinux.org/alpine|${ALPINE_MIRROR}|g" \
        /etc/apk/repositories \
    \
    && sed -i -E '/^[a-zA-Z0-9]/s/=[^=]+$//' /etc/apk/world \
    && apk upgrade --no-cache \
    \
    && apk add --no-cache --virtual .build-dependencies \
        build-base \
        linux-headers \
        nodejs-dev \
        py3-pip \
        python3-dev \
    \
    && apk add --no-cache \
        git \
        icu-data-full \
        nginx \
        nodejs \
        npm \
        openssh-client-default \
        patch \
    \
    && npm install \
        --allow-remote=all \
        --no-audit \
        --no-fund \
        --no-update-notifier \
        --omit=dev \
        --registry="${NPM_REGISTRY}" \
    && npm_config_build_from_source=true \
        npm_config_nodedir=/usr \
        npm rebuild @serialport/bindings-cpp \
    \
    && npm cache clear --force \
    \
    && echo -e "StrictHostKeyChecking no" >> /etc/ssh/ssh_config \
    \
    && apk del --no-cache --purge .build-dependencies \
    && rm -fr \
        /etc/nginx \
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
