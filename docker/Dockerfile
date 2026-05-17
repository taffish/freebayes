ARG FREEBAYES_VERSION=1.3.10
ARG SIMDE_VERSION=0.7.4
ARG INTERVALTREE_COMMIT=aa5937755000f1cd007402d03b6f7ce4427c5d21
ARG DEBIAN_MIRROR=http://deb.debian.org/debian
ARG DEBIAN_SECURITY_MIRROR=http://deb.debian.org/debian-security

FROM debian:12-slim AS builder

ARG FREEBAYES_VERSION
ARG SIMDE_VERSION
ARG INTERVALTREE_COMMIT
ARG DEBIAN_MIRROR
ARG DEBIAN_SECURITY_MIRROR
ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    sed -i \
      -e "s|http://deb.debian.org/debian-security|${DEBIAN_SECURITY_MIRROR}|g" \
      -e "s|http://deb.debian.org/debian|${DEBIAN_MIRROR}|g" \
      /etc/apt/sources.list.d/debian.sources; \
    for attempt in 1 2 3 4 5 6; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            build-essential \
            ca-certificates \
            curl \
            libhts-dev \
            libtabixpp-dev \
            libwfa2-dev \
            liblzma-dev \
            meson \
            ninja-build \
            pkg-config \
            zlib1g-dev; then \
        break; \
      fi; \
      if [ "$attempt" = "6" ]; then exit 1; fi; \
      sleep 5; \
    done; \
    apt-get clean; \
    rm -rf /var/lib/apt/lists/*

WORKDIR /tmp/build

RUN set -eux; \
    curl --retry 5 --retry-delay 2 --retry-all-errors -fsSL \
      "https://github.com/freebayes/freebayes/releases/download/v${FREEBAYES_VERSION}/freebayes-${FREEBAYES_VERSION}-src.tar.gz" \
      -o freebayes-src.tar.gz; \
    echo "f828738176b38987d40cd8180d68d77af90163384f4ed9a16bb05cfa2fdb5a71  freebayes-src.tar.gz" | sha256sum -c -; \
    tar -xzf freebayes-src.tar.gz; \
    curl --retry 5 --retry-delay 2 --retry-all-errors -fsSL \
      "https://github.com/simd-everywhere/simde/archive/refs/tags/v${SIMDE_VERSION}.tar.gz" \
      -o simde.tar.gz; \
    echo "d5ae61b045cc8fd0ae84cbc70289721b0c0a4c9c5d7fe296bcb7673b0ea595e8  simde.tar.gz" | sha256sum -c -; \
    tar -xzf simde.tar.gz; \
    curl --retry 5 --retry-delay 2 --retry-all-errors -fsSL \
      "https://raw.githubusercontent.com/ekg/intervaltree/${INTERVALTREE_COMMIT}/IntervalTree.h" \
      -o IntervalTree.h; \
    echo "46f0668b0b5396bd39fe7dc6d42264787208a070eb7e33cc55cd910e1e6f9da8  IntervalTree.h" | sha256sum -c -

WORKDIR /tmp/build/freebayes-1.3.10

RUN set -eux; \
    mkdir -p contrib/intervaltree; \
    cp /tmp/build/IntervalTree.h contrib/intervaltree/IntervalTree.h; \
    meson setup build \
      --prefix=/opt/freebayes \
      --buildtype release \
      -Dprefer_system_deps=false; \
    CPATH="${PWD}/contrib:/tmp/build/simde-${SIMDE_VERSION}" ninja -C build; \
    ninja -C build install; \
    install -m 0755 \
      scripts/freebayes-parallel \
      scripts/fasta_generate_regions.py \
      scripts/coverage_to_regions.py \
      scripts/vcffirstheader \
      scripts/bgziptabix \
      scripts/generate_freebayes_region_scripts.sh \
      scripts/sam_add_rg.pl \
      /opt/freebayes/bin/; \
    mkdir -p /opt/freebayes/share/freebayes; \
    cp -a README.md RELEASE-NOTES.md LICENSE examples scripts /opt/freebayes/share/freebayes/; \
    /opt/freebayes/bin/freebayes --version 2>&1 | grep -F "v${FREEBAYES_VERSION}" >/dev/null; \
    /opt/freebayes/bin/bamleftalign --help >/dev/null 2>&1 || true

FROM debian:12-slim

ENV DEBIAN_FRONTEND=noninteractive
ARG FREEBAYES_VERSION
ARG DEBIAN_MIRROR
ARG DEBIAN_SECURITY_MIRROR

COPY --from=builder /opt/freebayes /opt/freebayes

RUN set -eux; \
    sed -i \
      -e "s|http://deb.debian.org/debian-security|${DEBIAN_SECURITY_MIRROR}|g" \
      -e "s|http://deb.debian.org/debian|${DEBIAN_MIRROR}|g" \
      /etc/apt/sources.list.d/debian.sources; \
    for attempt in 1 2 3 4 5 6; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            bash \
            ca-certificates \
            libhts3 \
            libtabixpp0 \
            libwfa2-0 \
            liblzma5 \
            libvcflib-tools \
            parallel \
            perl \
            python3 \
            samtools \
            tabix \
            zlib1g; then \
        break; \
      fi; \
      if [ "$attempt" = "6" ]; then exit 1; fi; \
      sleep 5; \
    done; \
    apt-get clean; \
    rm -rf /var/lib/apt/lists/*

ENV PATH=/opt/freebayes/bin:${PATH}

RUN set -eux; \
    freebayes --version 2>&1 | grep -F "v${FREEBAYES_VERSION}" >/dev/null; \
    freebayes --help 2>&1 | grep -F "usage: freebayes" >/dev/null; \
    bamleftalign --help >/dev/null 2>&1 || true; \
    fasta_generate_regions.py --help >/dev/null; \
    coverage_to_regions.py 2>&1 | grep -F "usage:" >/dev/null; \
    freebayes-parallel 2>&1 | grep -F "usage:" >/dev/null; \
    command -v vcfstreamsort >/dev/null; \
    command -v vcfuniq >/dev/null; \
    command -v vcffilter >/dev/null; \
    command -v vcfallelicprimitives >/dev/null; \
    samtools --version >/dev/null; \
    bgzip --help >/dev/null; \
    tabix --help >/dev/null

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=freebayes
