FROM ubuntu:24.04 AS fetcher

ARG MOTHUR_VERSION=1.48.6
ARG MOTHUR_TAG_COMMIT=262b8cbe0c2976b06132ed26eb141468bc3019d7
ARG TARGETARCH
ARG MOTHUR_AMD64_SHA256=f24dfe61e04772f1cafa216c1e89ad94f2b0a7a9c3006ba7d93a6b1144a3f9c9
ARG MOTHUR_ARM64_SHA256=6b2c559c29a81a82fc6c5cc3cbc9a05dcc72c2ffe78f004e6b1499c9fe5fde20

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    for attempt in 1 2 3 4 5; do \
        rm -rf /var/lib/apt/lists/*; \
        if apt-get -o Acquire::Retries=5 update \
            && apt-get -o Acquire::Retries=5 install -y --no-install-recommends \
            ca-certificates \
            coreutils \
            curl \
            unzip; then \
            break; \
        fi; \
        if [ "$attempt" = "5" ]; then exit 1; fi; \
        sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

RUN set -eux; \
    arch="${TARGETARCH:-}"; \
    if [ -z "$arch" ]; then \
        case "$(uname -m)" in \
            x86_64) arch="amd64" ;; \
            aarch64) arch="arm64" ;; \
            *) echo "unsupported build architecture: $(uname -m)" >&2; exit 1 ;; \
        esac; \
    fi; \
    case "$arch" in \
        amd64) \
            asset="Mothur.linux_x86_64.noReadline.zip"; \
            sha256="$MOTHUR_AMD64_SHA256" ;; \
        arm64) \
            asset="Mothur.linux_arm64.noReadline.zip"; \
            sha256="$MOTHUR_ARM64_SHA256" ;; \
        *) echo "unsupported TARGETARCH: $arch" >&2; exit 1 ;; \
    esac; \
    curl --retry 5 --retry-delay 2 --retry-all-errors -fsSL \
        "https://github.com/mothur/mothur/releases/download/v${MOTHUR_VERSION}/${asset}" \
        -o /tmp/mothur.zip; \
    echo "${sha256}  /tmp/mothur.zip" | sha256sum -c -; \
    mkdir -p /tmp/mothur-src /opt/mothur/bin /opt/mothur/share/doc/mothur \
        /opt/mothur/share/licenses/mothur /opt/mothur/share/testdata; \
    unzip -q /tmp/mothur.zip -d /tmp/mothur-src; \
    install -m 0755 /tmp/mothur-src/mothur/mothur /opt/mothur/bin/mothur; \
    install -m 0755 /tmp/mothur-src/mothur/vsearch /opt/mothur/bin/vsearch; \
    install -m 0755 /tmp/mothur-src/mothur/uchime /opt/mothur/bin/uchime; \
    for optional in prefetch fasterq-dump; do \
        if [ -f "/tmp/mothur-src/mothur/${optional}" ]; then \
            install -m 0755 "/tmp/mothur-src/mothur/${optional}" "/opt/mothur/bin/${optional}"; \
        fi; \
    done; \
    install -m 0644 /tmp/mothur-src/mothur/LICENSE /opt/mothur/share/licenses/mothur/LICENSE; \
    { \
        printf "upstream_repo=https://github.com/mothur/mothur\n"; \
        printf "upstream_tag=v%s\n" "$MOTHUR_VERSION"; \
        printf "upstream_tag_commit=%s\n" "$MOTHUR_TAG_COMMIT"; \
        printf "runtime_source=official GitHub release noReadline binary\n"; \
        printf "runtime_asset=%s\n" "$asset"; \
        printf "runtime_asset_sha256=%s\n" "$sha256"; \
        printf "upstream_amd64_asset_sha256=%s\n" "$MOTHUR_AMD64_SHA256"; \
        printf "upstream_arm64_asset_sha256=%s\n" "$MOTHUR_ARM64_SHA256"; \
        printf "target_arch=%s\n" "$arch"; \
        printf "manual=https://mothur.org/wiki/mothur_manual/\n"; \
    } > /opt/mothur/share/doc/mothur/source.txt; \
    rm -rf /tmp/mothur.zip /tmp/mothur-src

FROM ubuntu:24.04

ARG MOTHUR_VERSION=1.48.6
ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    for attempt in 1 2 3 4 5; do \
        rm -rf /var/lib/apt/lists/*; \
        if apt-get -o Acquire::Retries=5 update \
            && apt-get -o Acquire::Retries=5 install -y --no-install-recommends \
            bash \
            bzip2 \
            ca-certificates \
            coreutils \
            file \
            grep \
            gzip \
            libc-bin \
            libbz2-1.0 \
            libgomp1 \
            libstdc++6 \
            sed \
            zlib1g; then \
            break; \
        fi; \
        if [ "$attempt" = "5" ]; then exit 1; fi; \
        sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

COPY --from=fetcher /opt/mothur /opt/mothur

ENV PATH=/opt/mothur/bin:${PATH}

RUN set -eux; \
    for cmd in mothur vsearch uchime; do \
        ln -sf "/opt/mothur/bin/${cmd}" "/usr/local/bin/${cmd}"; \
    done; \
    for optional in prefetch fasterq-dump; do \
        if [ -x "/opt/mothur/bin/${optional}" ]; then \
            ln -sf "/opt/mothur/bin/${optional}" "/usr/local/bin/${optional}"; \
        fi; \
    done

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

RUN cat > /usr/local/bin/taf-mothur-entrypoint <<'EOF'
#!/bin/sh
set -eu

usage() {
  cat <<'USAGE'
taf-mothur-entrypoint

Usage inside the TAFFISH wrapper:
  taf-mothur --run get.current
  taf-mothur --run summary.seqs help
  taf-mothur --run summary.seqs fasta=reads.fasta
  taf-mothur --batch commands.batch
  taf-mothur commands.batch

Use --run COMMAND [key=value ...] for shell-safe mothur command strings.
Put complex mothur syntax, comments, spaces, or multiple commands in a batch
file and run it with --batch FILE.
USAGE
}

die() {
  echo "taf-mothur-entrypoint: $*" >&2
  exit 2
}

if [ "$#" -eq 0 ]; then
  usage >&2
  exit 2
fi

case "$1" in
  -h|--help|help)
    usage
    exit 0
    ;;
  --run)
    shift
    [ "$#" -ge 1 ] || die "--run requires a mothur command name"
    command_name="$1"
    shift
    case "$command_name" in
      ""|*[!A-Za-z0-9._-]*)
        die "unsafe mothur command name: $command_name"
        ;;
    esac
    params=""
    for param in "$@"; do
      case "$param" in
        *['#();']*)
          die "unsafe parameter '$param'; use a mothur batch file for complex syntax"
          ;;
      esac
      if [ -z "$params" ]; then
        params="$param"
      else
        params="${params},${param}"
      fi
    done
    exec mothur "#${command_name}(${params})"
    ;;
  --batch)
    shift
    [ "$#" -eq 1 ] || die "--batch requires exactly one batch file path"
    exec mothur "$1"
    ;;
  --)
    shift
    exec mothur "$@"
    ;;
  *)
    exec mothur "$@"
    ;;
esac
EOF

RUN chmod 0755 /usr/local/bin/taf-mothur-entrypoint

RUN cat > /opt/mothur/share/testdata/mothur-smoke.sh <<'EOF'
#!/bin/sh
set -eu

tmp="${1:-/tmp/taf-mothur-smoke-$$}"
rm -rf "$tmp"
mkdir -p "$tmp"
trap 'rm -rf "$tmp"' EXIT
cd "$tmp"

run_logged() {
  log="$1"
  shift
  if ! "$@" > "$log" 2>&1; then
    cat "$log" >&2
    exit 1
  fi
}

cat > tiny.fasta <<'FASTA'
>seq1
ACGTACGTACGT
>seq2
ACGTACGTACGA
>seq3
ACGTACGTACGT
FASTA

run_logged version.log mothur "#get.current()"
grep -F "mothur v.1.48.6" version.log >/dev/null || { cat version.log >&2; exit 1; }

run_logged help.log mothur "#summary.seqs(help)"
grep -F "summary.seqs" help.log >/dev/null || { cat help.log >&2; exit 1; }

run_logged summary.log mothur "#summary.seqs(fasta=tiny.fasta)"
test -s tiny.summary
grep -F "seq1" tiny.summary >/dev/null || { cat tiny.summary >&2; exit 1; }
grep -F "seq3" tiny.summary >/dev/null || { cat tiny.summary >&2; exit 1; }

run_logged unique.log mothur "#unique.seqs(fasta=tiny.fasta)"
test -s tiny.unique.fasta
test -s tiny.count_table
grep -F ">seq1" tiny.unique.fasta >/dev/null || { cat tiny.unique.fasta >&2; exit 1; }
grep -F "seq1	2" tiny.count_table >/dev/null || { cat tiny.count_table >&2; exit 1; }
grep -F "seq2	1" tiny.count_table >/dev/null || { cat tiny.count_table >&2; exit 1; }

rm -f tiny.summary tiny.unique.fasta tiny.count_table
run_logged entry_summary.log taf-mothur-entrypoint --run summary.seqs fasta=tiny.fasta
test -s tiny.summary
grep -F "seq1" tiny.summary >/dev/null || { cat tiny.summary >&2; exit 1; }

cat > commands.batch <<'BATCH'
summary.seqs(fasta=tiny.fasta)
unique.seqs(fasta=tiny.fasta)
BATCH
rm -f tiny.summary tiny.unique.fasta tiny.count_table
run_logged batch.log taf-mothur-entrypoint --batch commands.batch
test -s tiny.summary
test -s tiny.unique.fasta
test -s tiny.count_table

cat > nomatch.fasta <<'FASTA'
>unmatched
CCCCCCCCCCCC
FASTA
cat > nomatch.oligos <<'OLIGOS'
forward	AAAA
reverse	TTTT
OLIGOS
run_logged pcr_nomatch_keep.log mothur "#pcr.seqs(fasta=nomatch.fasta,oligos=nomatch.oligos,nomatch=keep,processors=1)"
test -s nomatch.pcr.fasta
grep -F ">unmatched" nomatch.pcr.fasta >/dev/null || { cat nomatch.pcr.fasta >&2; exit 1; }
grep -Fx "CCCCCCCCCCCC" nomatch.pcr.fasta >/dev/null || { cat nomatch.pcr.fasta >&2; exit 1; }
test ! -e nomatch.bad.accnos
test ! -e nomatch.scrap.pcr.fasta

vsearch --version > vsearch.version 2>&1
grep -F "vsearch" vsearch.version >/dev/null || { cat vsearch.version >&2; exit 1; }

uchime --help > uchime.help 2>&1 || true
grep -E "UCHIME|uchime|Usage" uchime.help >/dev/null || { cat uchime.help >&2; exit 1; }
EOF

# Keep Dockerfile checks lightweight for QEMU arm64 builds. The complete tiny
# FASTA, batch, pcr.seqs regression, vsearch, and uchime paths run in [smoke].
RUN set -eux; \
    chmod 0755 /opt/mothur/share/testdata/mothur-smoke.sh; \
    tmp=/tmp/mothur-build-check; \
    rm -rf "$tmp"; \
    mkdir -p "$tmp"; \
    cd "$tmp"; \
    mothur "#get.current()" 2>&1 | grep -F "mothur v.${MOTHUR_VERSION}" >/dev/null; \
    mothur "#summary.seqs(help)" 2>&1 | grep -F "summary.seqs" >/dev/null; \
    taf-mothur-entrypoint --run get.current 2>&1 | grep -F "mothur v.${MOTHUR_VERSION}" >/dev/null; \
    taf-mothur-entrypoint --run summary.seqs help 2>&1 | grep -F "summary.seqs" >/dev/null; \
    vsearch --version 2>&1 | grep -F "vsearch" >/dev/null; \
    (uchime --help 2>&1 || true) | grep -E "UCHIME|uchime|Usage" >/dev/null; \
    for cmd in mothur taf-mothur-entrypoint vsearch uchime; do command -v "$cmd" >/dev/null; done; \
    : > mothur-ldd.txt; \
    for cmd in mothur vsearch uchime; do ldd "$(command -v "$cmd")" >> mothur-ldd.txt 2>&1 || true; done; \
    for optional in prefetch fasterq-dump; do \
        if command -v "$optional" >/dev/null; then ldd "$(command -v "$optional")" >> mothur-ldd.txt 2>&1 || true; fi; \
    done; \
    if grep -F "not found" mothur-ldd.txt; then exit 1; fi; \
    cd /; \
    rm -rf "$tmp"

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=mothur
