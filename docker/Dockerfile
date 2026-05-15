ARG CPC2_VERSION=1.0.1
ARG BIOPYTHON_VERSION=1.85
ARG NUMPY_VERSION=1.26.4
ARG SIX_VERSION=1.16.0

FROM python:3.11-slim-bookworm AS builder

ENV DEBIAN_FRONTEND=noninteractive
ARG CPC2_VERSION

RUN set -eux; \
    for attempt in 1 2 3; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            g++ \
            make; then \
        break; \
      fi; \
      if [ "$attempt" = "3" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

WORKDIR /tmp/build/cpc2

RUN python -c "import urllib.request; urllib.request.urlretrieve('https://github.com/gao-lab/CPC2_standalone/archive/refs/tags/v${CPC2_VERSION}.tar.gz', 'cpc2.tar.gz')" \
 && tar -xzf cpc2.tar.gz --strip-components=1 \
 && tar -xzf libs/libsvm/libsvm-3.18.tar.gz -C libs/libsvm \
 && make -C libs/libsvm/libsvm-3.18 -j"$(nproc)" \
      CXXFLAGS="-O3 -fPIC -static-libstdc++ -static-libgcc" \
 && mkdir -p /opt/cpc2 \
 && cp -a bin data libs /opt/cpc2/ \
 && printf "%s\n" "${CPC2_VERSION}" > /opt/cpc2/VERSION \
 && chmod -R a+rX /opt/cpc2 \
 && chmod 0755 /opt/cpc2/bin/*.py \
 && chmod 0755 /opt/cpc2/libs/libsvm/libsvm-3.18/svm-scale \
               /opt/cpc2/libs/libsvm/libsvm-3.18/svm-predict \
 && python -m py_compile /opt/cpc2/bin/CPC2.py \
                       /opt/cpc2/bin/compress.py \
                       /opt/cpc2/bin/seqio.py

FROM python:3.11-slim-bookworm

ARG CPC2_VERSION
ARG BIOPYTHON_VERSION
ARG NUMPY_VERSION
ARG SIX_VERSION

RUN pip install --no-cache-dir --only-binary=:all: \
      "biopython==${BIOPYTHON_VERSION}" \
      "numpy==${NUMPY_VERSION}" \
      "six==${SIX_VERSION}"

COPY --from=builder /opt/cpc2 /opt/cpc2

ENV PATH=/opt/cpc2/bin:/opt/cpc2/libs/libsvm/libsvm-3.18:${PATH}

RUN set -eux; \
    printf '#!/bin/sh\npython /opt/cpc2/bin/CPC2.py "$@"\n' > /usr/local/bin/CPC2.py; \
    chmod 0755 /usr/local/bin/CPC2.py; \
    ln -s /opt/cpc2/libs/libsvm/libsvm-3.18/svm-scale /usr/local/bin/svm-scale; \
    ln -s /opt/cpc2/libs/libsvm/libsvm-3.18/svm-predict /usr/local/bin/svm-predict

RUN set -eux; \
    test "$(cat /opt/cpc2/VERSION)" = "${CPC2_VERSION}"; \
    CPC2.py -h | grep -F "Usage: CPC2.py" >/dev/null; \
    CPC2.py --version | grep -F "CPC2.py 0.1" >/dev/null; \
    command -v svm-scale >/dev/null; \
    command -v svm-predict >/dev/null; \
    test -s /opt/cpc2/data/cpc2.model; \
    test -s /opt/cpc2/data/cpc2.range; \
    python -c "import Bio, numpy, six; import sys; sys.path.insert(0, '/opt/cpc2/bin'); import seqio, compress"

RUN set -eux; \
    mkdir -p /tmp/taf-cpc2-test; \
    cd /tmp/taf-cpc2-test; \
    printf ">coding\nATGGCCATTGTAATGGGCCGCTGAAAGGGTGCCCGATAG\n>noncoding\nTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTT\n" > input.fa; \
    CPC2.py -i input.fa -o cpc2-out >/dev/null; \
    test -s cpc2-out.txt; \
    head -n 1 cpc2-out.txt | grep -F "coding_probability" >/dev/null; \
    grep -E "coding|noncoding" cpc2-out.txt >/dev/null; \
    CPC2.py -i input.fa -o cpc2-orf --ORF >/dev/null; \
    test -s cpc2-orf.txt; \
    head -n 1 cpc2-orf.txt | grep -F "ORF_Start" >/dev/null; \
    CPC2.py -i input.fa -o cpc2-reverse -r >/dev/null; \
    test -s cpc2-reverse.txt; \
    cd /; \
    rm -rf /tmp/taf-cpc2-test

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=cpc2
