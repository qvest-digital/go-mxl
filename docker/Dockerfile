# syntax=docker/dockerfile:1.29
#
# go-mxl builder + runtime base images.
#
# - libfabric-stack: Debian trixie with rdma-core and libfabric built
#   from upstream release tarballs, installed under /opt/libfabric.
#   Cached independently from builder and runtime -- only invalidates
#   when the RDMA_CORE_VERSION / LIBFABRIC_VERSION ARGs or the base
#   image change.
# - builder: Debian trixie with the Go toolchain, clang-19, and libmxl
#   + libmxl-fabrics installed under /opt/libmxl. Downstream projects
#   FROM this as their build stage; the libmxl pkg-config files are
#   already on PKG_CONFIG_PATH so `#cgo pkg-config: libmxl
#   libmxl-fabrics` resolves out of the box.
# - runtime: Debian trixie-slim with the libmxl runtime shared objects
#   and libfabric. No toolchain, no headers, no vcpkg artefacts.
#
# Whatever a stage compiles from source or unpacks from a download,
# record it with docker/sbom.sh in the same RUN: no package manager
# tracks it, so the image SBOM lists it only through these CycloneDX
# fragments under /opt/<prefix>/share/sbom/, which every image built
# FROM builder or runtime inherits. The same RUN copies the
# component's license texts to /usr/share/licenses/<component>/. See
# docs/docker.md.
#
# The libmxl revision is taken from .github/libmxl.version (a GitHub
# tree URL); pass --build-arg LIBMXL_VERSION=<url> to override.
#
# libfabric does not come from Debian: trixie ships 2.1, but EFA on
# AWS needs >=2.4 to register PROT_READ-only memory (dmf-mxl/mxl#516),
# and Debian's build has --enable-efa off / no EFA ibverbs provider.
# The libfabric-stack stage below builds libfabric and rdma-core from
# upstream releases instead, so EFA, verbs (all rdma-core providers),
# tcp, udp, and shm are all compiled in.

# Each tarball below is checked against its SHA-256, so a moved tag or
# a swapped file fails the build. A version bump updates its
# checksum in the same change.
# renovate: datasource=golang-version depName=go
ARG GO_VERSION=1.26.12
ARG GO_SHA256_AMD64=625e6b3f7170876645a980a9c5813c1bba8b3182ba2d06f002b8dcbb599b9f1f
ARG GO_SHA256_ARM64=f9d17b1a3568a74cf5ff519f43de64dd6b90460fb0fc875324b3df8aba991428
ARG DEBIAN_TAG=13

# renovate: datasource=github-releases depName=linux-rdma/rdma-core
ARG RDMA_CORE_VERSION=v64.0
ARG RDMA_CORE_SHA256=578ee82131b5aba9bbadaebaa624d2e873ec4103aac712ced74aedcae7bab0da
# renovate: datasource=github-releases depName=ofiwg/libfabric
ARG LIBFABRIC_VERSION=v2.6.0
ARG LIBFABRIC_SHA256=16b3652f5f3ac59264443c768e79be5170efed82579d59db31be9a30649a0e5a

# vcpkg at a fixed commit, which also fixes the vcpkg tool that
# bootstrap-vcpkg.sh downloads and checks.
ARG VCPKG_COMMIT=fe8e78fac7df2793f9848ed0d27aa59d9c035998

# Minimum shadow (passwd, login.defs) of the builder and runtime stages,
# which both install the newest trixie-security release and check it.
ARG SHADOW_MIN=1:4.17.5-0+deb13u1


# Stage 1: build the full rdma-core + libfabric userspace stack from
# upstream releases, installed under /opt/libfabric. Cached
# independently from builder and runtime -- only invalidates when the
# version ARGs above (or the base image) change.
FROM debian:${DEBIAN_TAG} AS libfabric-stack

ARG RDMA_CORE_VERSION
ARG RDMA_CORE_SHA256
ARG LIBFABRIC_VERSION
ARG LIBFABRIC_SHA256

RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      build-essential cmake ninja-build pkg-config \
      autoconf automake libtool m4 patch \
      libnl-3-dev libnl-route-3-dev libudev-dev libsystemd-dev \
      python3 \
      curl ca-certificates jq \
 && rm -rf /var/lib/apt/lists/*

COPY docker/sbom.sh /tmp/sbom.sh

# rdma-core: ships libibverbs, librdmacm, and the full set of
# userspace verbs providers (efa, mlx5, mlx4, hns, irdma, siw, rxe,
# …). All shared, no pyverbs, no man pages.
#
# CMAKE_INSTALL_SYSCONFDIR is pinned to /opt/libfabric/etc so that
# rdma-core's CONFIG_DIR (${SYSCONFDIR}/libibverbs.d) and the matching
# compile-time macro inside libibverbs.so.1 both land inside the
# /opt/libfabric prefix. Without the override, GNUInstallDirs picks
# /etc/opt/libfabric for a /opt prefix per FHS, the .driver files
# install outside the prefix, the single `COPY --from=libfabric-stack
# /opt/libfabric/ /opt/libfabric/` below misses them, and the runtime
# verbs provider returns -FI_ENODATA because libibverbs sees no
# drivers.
RUN set -eu; \
    v=${RDMA_CORE_VERSION#v}; \
    url="https://github.com/linux-rdma/rdma-core/archive/refs/tags/${RDMA_CORE_VERSION}.tar.gz"; \
    curl -fsSL -o /tmp/rdma-core.tar.gz "$url"; \
    echo "${RDMA_CORE_SHA256}  /tmp/rdma-core.tar.gz" | sha256sum -c -; \
    sh /tmp/sbom.sh source /opt/libfabric/share/sbom/libfabric-stack.cdx.json \
      rdma-core "$v" "pkg:github/linux-rdma/rdma-core@${RDMA_CORE_VERSION}" \
      "$url" /tmp/rdma-core.tar.gz; \
    tar -xzf /tmp/rdma-core.tar.gz -C /tmp; \
    rm /tmp/rdma-core.tar.gz; \
    cd /tmp/rdma-core-${v}; \
    mkdir -p /usr/share/licenses/rdma-core; \
    cp --parents COPYING.md COPYING.BSD_* ccan/LICENSE.* \
      providers/*/COPYING /usr/share/licenses/rdma-core/; \
    cmake -B build -G Ninja \
        -DCMAKE_INSTALL_PREFIX=/opt/libfabric \
        -DCMAKE_INSTALL_SYSCONFDIR=/opt/libfabric/etc \
        -DCMAKE_BUILD_TYPE=Release \
        -DNO_PYVERBS=1 -DNO_MAN_PAGES=1 -DENABLE_STATIC=0; \
    ninja -C build; \
    ninja -C build install; \
    rm -rf /tmp/rdma-core-${v}

# libfabric: stable providers stay at "auto" so they enable themselves
# when their deps are present (efa + verbs find the rdma-core install
# above; tcp / udp / shm / sm2 / rxm / rxd have no external deps). The
# --disable list explicitly turns off vendor providers we have no SDK
# for and experimental providers we do not want surprise-enabling on a
# future libfabric bump.
#
# docker/patches/libfabric/*.patch are applied in name order with no
# fuzz, so a LIBFABRIC_VERSION bump the patches no longer fit fails
# the build instead of shipping without them.
COPY docker/patches/libfabric/ /tmp/libfabric-patches/
RUN set -eu; \
    v=${LIBFABRIC_VERSION#v}; \
    url="https://github.com/ofiwg/libfabric/archive/refs/tags/${LIBFABRIC_VERSION}.tar.gz"; \
    curl -fsSL -o /tmp/libfabric.tar.gz "$url"; \
    echo "${LIBFABRIC_SHA256}  /tmp/libfabric.tar.gz" | sha256sum -c -; \
    sh /tmp/sbom.sh source /opt/libfabric/share/sbom/libfabric-stack.cdx.json \
      libfabric "$v" "pkg:github/ofiwg/libfabric@${LIBFABRIC_VERSION}" \
      "$url" /tmp/libfabric.tar.gz /tmp/libfabric-patches/*.patch; \
    tar -xzf /tmp/libfabric.tar.gz -C /tmp; \
    rm /tmp/libfabric.tar.gz; \
    cd /tmp/libfabric-${v}; \
    mkdir -p /usr/share/licenses/libfabric; \
    cp COPYING /usr/share/licenses/libfabric/; \
    for p in /tmp/libfabric-patches/*.patch; do \
      patch -p1 --forward --fuzz=0 --no-backup-if-mismatch < "$p"; \
    done; \
    rm -rf /tmp/libfabric-patches; \
    PKG_CONFIG_PATH=/opt/libfabric/lib/pkgconfig \
    CPPFLAGS=-I/opt/libfabric/include \
    LDFLAGS="-L/opt/libfabric/lib -Wl,-rpath-link,/opt/libfabric/lib" \
    ./autogen.sh; \
    PKG_CONFIG_PATH=/opt/libfabric/lib/pkgconfig \
    CPPFLAGS=-I/opt/libfabric/include \
    LDFLAGS="-L/opt/libfabric/lib -Wl,-rpath-link,/opt/libfabric/lib" \
    ./configure --prefix=/opt/libfabric \
        --disable-debug --disable-static \
        --disable-psm2 --disable-psm3 --disable-opx \
        --disable-usnic --disable-cxi \
        --disable-mlx --disable-ucx \
        --disable-mrail --disable-lpp --disable-lnx; \
    make -j"$(nproc)"; \
    make install; \
    rm -rf /tmp/libfabric-${v}


FROM debian:${DEBIAN_TAG} AS builder

ARG GO_VERSION
ARG GO_SHA256_AMD64
ARG GO_SHA256_ARM64
ARG VCPKG_COMMIT
ARG SHADOW_MIN
# buildx auto-populates TARGETARCH (amd64, arm64, …) when a value is
# not supplied. An explicit default would shadow that, so leave it
# blank.
ARG TARGETARCH

# gstreamer-dev satisfies libmxl's bundled gstreamer plugin build; the
# plugin itself is pruned out of the runtime image. libnl/libudev
# runtime libs are pulled in so the rdma-core .so's COPY'd from
# libfabric-stack resolve at link time (libmxl-fabrics links against
# libfabric, which links against librdmacm/libibverbs, which link
# against libnl). clang-tools-19 carries clang-scan-deps, which CMake
# runs to scan libmxl's C++20 sources for module dependencies.
# passwd and login.defs are installed to take the trixie-security shadow
# that the base image lacks; the check fails the build below
# SHADOW_MIN.
RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      build-essential cmake ninja-build clang-19 clang-tools-19 lld-19 \
      pkg-config bison flex curl zip unzip tar git ca-certificates jq \
      libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev \
      libnl-3-200 libnl-route-3-200 libudev1 \
      passwd login.defs \
 && for p in passwd login.defs; do \
      v=$(dpkg-query -W -f='${Version}' "$p") \
      && { dpkg --compare-versions "$v" ge "${SHADOW_MIN}" \
           || { echo "$p $v is below ${SHADOW_MIN}" >&2; exit 1; }; }; \
    done \
 && rm -rf /var/lib/apt/lists/* \
 && ln -sf /usr/bin/clang-19    /usr/local/bin/clang \
 && ln -sf /usr/bin/clang++-19  /usr/local/bin/clang++ \
 && ln -sf /usr/bin/ld.lld-19   /usr/local/bin/ld.lld \
 && ln -sf /usr/bin/clang-scan-deps-19 /usr/local/bin/clang-scan-deps

RUN set -eu; \
    case "$TARGETARCH" in \
      amd64) sha=$GO_SHA256_AMD64 ;; \
      arm64) sha=$GO_SHA256_ARM64 ;; \
      *) echo "no Go checksum for $TARGETARCH" >&2; exit 1 ;; \
    esac; \
    curl -fsSL -o /tmp/go.tar.gz "https://go.dev/dl/go${GO_VERSION}.linux-${TARGETARCH}.tar.gz"; \
    echo "$sha  /tmp/go.tar.gz" | sha256sum -c -; \
    tar -C /usr/local -xzf /tmp/go.tar.gz; \
    rm /tmp/go.tar.gz
ENV PATH=/usr/local/go/bin:${PATH} \
    GOTOOLCHAIN=local

# libmxl's CMake presets take the toolchain file from $VCPKG_ROOT.
# --filter=tree:0 keeps the clone small but still lets `git show`
# resolve the builtin-baseline commit referenced in libmxl's vcpkg.json;
# plain --depth 1 breaks vcpkg's baseline checkout.
RUN git clone --filter=tree:0 https://github.com/microsoft/vcpkg.git /root/vcpkg \
 && git -C /root/vcpkg checkout --quiet "$VCPKG_COMMIT" \
 && /root/vcpkg/bootstrap-vcpkg.sh -disableMetrics
ENV VCPKG_ROOT=/root/vcpkg \
    PATH=/root/vcpkg:${PATH}

# Pull in the rdma-core + libfabric userspace stack from the dedicated
# build stage. ld.so.conf.d/libfabric.conf wires /opt/libfabric/lib
# into the dynamic linker search path so libfabric.so.1 resolves
# without LD_LIBRARY_PATH at link time.
COPY --from=libfabric-stack /opt/libfabric/ /opt/libfabric/
COPY --from=libfabric-stack /usr/share/licenses/ /usr/share/licenses/
RUN echo /opt/libfabric/lib > /etc/ld.so.conf.d/libfabric.conf \
 && ldconfig

# PKG_CONFIG_PATH must point at libfabric.pc before the libmxl build
# below runs cmake (the .pc file is not on the default search path
# because it lives in /opt/libfabric/lib/pkgconfig). The libmxl install
# populates /opt/libmxl/lib/pkgconfig at the end of its RUN, so
# prepending that entry now is harmless — pkg-config silently skips
# non-existent dirs.
ENV PKG_CONFIG_PATH=/opt/libfabric/lib/pkgconfig:/opt/libmxl/lib/pkgconfig \
    LD_LIBRARY_PATH=/opt/libmxl/lib:/opt/libfabric/lib \
    PATH=/opt/libfabric/bin:${PATH}

ARG LIBMXL_VERSION=
COPY .github/libmxl.version /tmp/libmxl.version
COPY docker/sbom.sh /tmp/sbom.sh
RUN set -eu; \
    url=${LIBMXL_VERSION:-$(tr -d '[:space:]' < /tmp/libmxl.version)}; \
    rest=${url#https://github.com/}; \
    repo=${rest%%/tree/*}; \
    ref=${rest#*/tree/}; \
    if [ "$rest" = "$ref" ] || [ -z "$repo" ] || [ -z "$ref" ]; then \
      echo "expected https://github.com/<owner>/<repo>/tree/<ref>, got: $url" >&2; \
      exit 1; \
    fi; \
    git clone "https://github.com/$repo.git" /tmp/mxl; \
    git -C /tmp/mxl checkout "$ref"; \
    cd /tmp/mxl; \
    cmake --preset Linux-Clang-Release \
          -DBUILD_DOCS=OFF \
          -DMXL_ENABLE_FABRICS_OFI=ON \
          -DCMAKE_INSTALL_PREFIX=/opt/libmxl; \
    cmake --build  build/Linux-Clang-Release; \
    cmake --install build/Linux-Clang-Release; \
    # libmxl.pc and libmxl-fabrics.pc declare `Requires.private: spdlog`
    # (and fmt). `cmake --install` only ships libmxl's own .pc files;
    # vcpkg's spdlog.pc/fmt.pc live in the build tree. Copy them into
    # the install prefix so the image is self-contained on a single
    # PKG_CONFIG_PATH entry. spdlog and fmt are statically linked into
    # libmxl{,-fabrics}.so, so the runtime image needs neither.
    # vcpkg installs into a single per-host directory under
    # vcpkg_installed/ (e.g. x64-linux/ on amd64, arm64-linux/ on
    # arm64); the *-linux/ glob matches it without arch detection.
    cp build/Linux-Clang-Release/vcpkg_installed/*-linux/lib/pkgconfig/*.pc \
       /opt/libmxl/lib/pkgconfig/; \
    sh /tmp/sbom.sh git /opt/libmxl/share/sbom/libmxl.cdx.json libmxl /tmp/mxl; \
    sh /tmp/sbom.sh git /opt/libmxl/share/sbom/libmxl.cdx.json vcpkg "$VCPKG_ROOT"; \
    sh /tmp/sbom.sh vcpkg /opt/libmxl/share/sbom/libmxl.cdx.json \
      build/Linux-Clang-Release/vcpkg_installed; \
    # The license texts cover the same components as the SBOM: every
    # port but the build-time vcpkg-* helpers.
    mkdir -p /usr/share/licenses/libmxl /usr/share/licenses/vcpkg; \
    cp -r LICENSE.txt LICENSES /usr/share/licenses/libmxl/; \
    # libmxl-fabrics compiles in Base64.hpp, which carries its MIT notice
    # and copyright line only in the file header. LICENSES/MIT.txt is the
    # bare template, so the header text is shipped as a notice of its own.
    b64=lib/fabrics/ofi/src/internal/Base64.hpp; \
    { sed -n '1s|^// SPDX-FileCopyrightText: ||p' "$b64"; echo; \
      sed -n '\|^//|!q; \|^// Permission is hereby|,$s|^// \{0,1\}||p' \
        "$b64"; \
    } > /usr/share/licenses/libmxl/Base64-MIT.txt; \
    grep -q '^Copyright (c) 2019 Tobias Locker$' \
      /usr/share/licenses/libmxl/Base64-MIT.txt; \
    grep -q '^Permission is hereby granted' \
      /usr/share/licenses/libmxl/Base64-MIT.txt; \
    tail -n 1 /usr/share/licenses/libmxl/Base64-MIT.txt \
      | grep -q '^SOFTWARE\.$'; \
    cp "$VCPKG_ROOT/LICENSE.txt" /usr/share/licenses/vcpkg/; \
    for f in build/Linux-Clang-Release/vcpkg_installed/*-linux/share/*/copyright; do \
      port=$(basename "$(dirname "$f")"); \
      case $port in vcpkg-*) continue ;; esac; \
      mkdir -p "/usr/share/licenses/$port"; \
      cp "$f" "/usr/share/licenses/$port/"; \
    done; \
    rm -rf /tmp/mxl /tmp/libmxl.version /tmp/sbom.sh

# `go build` runs `git status` for -buildvcs stamping. When the image
# is mounted on a checkout owned by an arbitrary uid, git refuses with
# the safe.directory error unless we whitelist it.
RUN git config --system --add safe.directory '*'

WORKDIR /src


FROM debian:${DEBIAN_TAG}-slim AS runtime

# Debian's libfabric1 used to drag libnuma1/libuv1/libstdc++6 in as
# transitive deps; the upstream-built libfabric does not, so they are
# listed explicitly. libnl-3-200 / libnl-route-3-200 / libudev1 are
# the runtime link deps of the rdma-core shared objects COPY'd from
# libfabric-stack.
RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      ca-certificates libnuma1 libuv1 libstdc++6 \
      libnl-3-200 libnl-route-3-200 libudev1 \
 && rm -rf /var/lib/apt/lists/*

# debian:${DEBIAN_TAG}-slim ships libzstd1 without the fix for
# CVE-2026-124851, OpenSSL without the fixes for CVE-2026-107494 and
# CVE-2026-124709, glibc without the fix for CVE-2026-136270, and
# shadow (passwd, login.defs) without the fixes for CVE-2026-135901 and
# CVE-2026-150246, each published since through trixie-security.
# Installing a package takes the newest version the archive has; the
# checks fail the build below the fixed one. Drop a package from this
# block once the base image itself ships it at or above its minimum.
ARG ZSTD_MIN=1.5.7+dfsg-1+deb13u1
ARG OPENSSL_MIN=3.5.10-1~deb13u1
ARG LIBC_MIN=2.41-12+deb13u6
ARG SHADOW_MIN
RUN apt-get update \
 && apt-get install -y --no-install-recommends libzstd1 \
      openssl libssl3t64 openssl-provider-legacy libc6 libc-bin \
      passwd login.defs \
 && check() { v=$(dpkg-query -W -f='${Version}' "$1") \
      && { dpkg --compare-versions "$v" ge "$2" \
           || { echo "$1 $v is below $2" >&2; exit 1; }; }; } \
 && check libzstd1 "${ZSTD_MIN}" \
 && check openssl "${OPENSSL_MIN}" \
 && check libssl3t64 "${OPENSSL_MIN}" \
 && check openssl-provider-legacy "${OPENSSL_MIN}" \
 && check libc6 "${LIBC_MIN}" \
 && check libc-bin "${LIBC_MIN}" \
 && check passwd "${SHADOW_MIN}" \
 && check login.defs "${SHADOW_MIN}" \
 && rm -rf /var/lib/apt/lists/*

# Pull in the rdma-core + libfabric userspace stack from the dedicated
# build stage. ld.so.conf.d/libfabric.conf matches what is written in
# the builder stage so /opt/libfabric/lib/libfabric.so.1 resolves
# without LD_LIBRARY_PATH.
COPY --from=libfabric-stack /opt/libfabric/ /opt/libfabric/
RUN echo /opt/libfabric/lib > /etc/ld.so.conf.d/libfabric.conf \
 && ldconfig

COPY --from=builder /opt/libmxl/lib/ /opt/libmxl/lib/
COPY --from=builder /opt/libmxl/share/sbom/ /opt/libmxl/share/sbom/
# The libfabric-stack texts arrive through builder, which carries them
# too.
COPY --from=builder /usr/share/licenses/ /usr/share/licenses/
# Drop install-time artefacts (pkg-config, cmake exports) and libmxl's
# bundled gstreamer plugin — the latter pulls a full gstreamer runtime
# that this image deliberately omits.
RUN rm -rf \
      /opt/libmxl/lib/pkgconfig \
      /opt/libmxl/lib/cmake \
      /opt/libmxl/lib/gstreamer-1.0

ENV LD_LIBRARY_PATH=/opt/libmxl/lib:/opt/libfabric/lib
