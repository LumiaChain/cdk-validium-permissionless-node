# syntax=docker/dockerfile:1
#
# Slim cdk-erigon image: the unmodified binary from the official image and the
# files it needs at runtime, on an empty base. No shell, no package manager.
#
# The official image is Alpine-based, so the binary is linked against musl. It
# needs the musl loader, libstdc++ and libgcc_s from that same image; the
# libraries of a glibc-based base image will not work.

ARG CDK_ERIGON_VERSION=v2.65.0-RC2

FROM ghcr.io/0xpolygon/cdk-erigon:${CDK_ERIGON_VERSION} AS upstream
USER root
RUN set -eux; \
    mkdir -p /rootfs/lib /rootfs/usr/lib /rootfs/usr/local/bin /rootfs/usr/share \
             /rootfs/etc/ssl/certs /rootfs/tmp /rootfs/root /rootfs/data \
             /rootfs/home/erigon/.local/share/erigon; \
    cp /usr/local/bin/cdk-erigon /rootfs/usr/local/bin/; \
    cp -a /lib/ld-musl-*.so.1 /lib/libc.musl-*.so.1 /rootfs/lib/; \
    cp -a /usr/lib/libstdc++.so.6* /usr/lib/libgcc_s.so.1 /rootfs/usr/lib/; \
    cp /etc/ssl/certs/ca-certificates.crt /rootfs/etc/ssl/certs/; \
    cp -a /usr/share/zoneinfo /rootfs/usr/share/; \
    printf 'root:x:0:0:root:/root:/sbin/nologin\nerigon:x:1000:1000::/home/erigon:/sbin/nologin\n' > /rootfs/etc/passwd; \
    printf 'root:x:0:\nerigon:x:1000:\n' > /rootfs/etc/group; \
    chmod 1777 /rootfs/tmp; \
    chmod 700 /rootfs/root; \
    chown -R 1000:1000 /rootfs/home/erigon /rootfs/data

FROM scratch
ARG CDK_ERIGON_VERSION
COPY --from=upstream /rootfs/ /
ENV PATH=/usr/local/bin \
    HOME=/home/erigon \
    SSL_CERT_FILE=/etc/ssl/certs/ca-certificates.crt
# Same user and working directory as the official image.
USER 1000:1000
WORKDIR /home/erigon
EXPOSE 8545 8546 9000 9090
LABEL org.opencontainers.image.title="cdk-erigon-slim" \
      org.opencontainers.image.description="cdk-erigon binary from the official image on an empty base, without a shell or package manager" \
      org.opencontainers.image.source="https://github.com/LumiaChain/cdk-validium-permissionless-node" \
      org.opencontainers.image.version="${CDK_ERIGON_VERSION}" \
      org.opencontainers.image.base.name="ghcr.io/0xpolygon/cdk-erigon:${CDK_ERIGON_VERSION}" \
      org.opencontainers.image.licenses="LGPL-3.0-or-later"
ENTRYPOINT ["/usr/local/bin/cdk-erigon"]
