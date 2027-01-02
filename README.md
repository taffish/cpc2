# CPC2

CPC2 estimates the protein-coding potential of transcript sequences in FASTA files.

CPC2 is developed by the [CPC2 project](https://github.com/gao-lab/CPC2_standalone). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `cpc2` · `1.0.1-r1`

📖 **Usage guide** — See how to install and use this version on [TAFFISH Hub](https://taffish.github.io/en/apps/cpc2/1.0.1-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/cpc2) and [GHCR](https://github.com/taffish/cpc2/pkgs/container/cpc2).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

CPC2 standalone 1.0.1 includes `CPC2.py`, its coding-potential model files and the LIBSVM utilities `svm-scale` and `svm-predict`. The script itself reports `CPC2.py 0.1`.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install cpc2 1.0.1-r1
```

## Quick Start

Provide transcript sequences in `transcripts.fa`. Use a new `cpc2-result` prefix without a filename extension.

```sh
taf-cpc2-v1.0.1-r1 -i transcripts.fa -o cpc2-result
```

Open `cpc2-result.txt` for the coding potential results by transcript.

## Usage

Show TAFFISH app help:

```sh
taf-cpc2 --help
```

Show the TAFFISH package version:

```sh
taf-cpc2 --version
```

Show upstream CPC2 help:

```sh
taf-cpc2 CPC2.py -h
taf-cpc2 -- -h
```

Run CPC2 on a transcript FASTA file:

```sh
taf-cpc2 -i transcripts.fa -o cpc2-result
```

The output table is written to:

```text
cpc2-result.txt
```

Check the reverse strand as well:

```sh
taf-cpc2 -i transcripts.fa -o cpc2-reverse -r
```

Add the longest ORF start coordinate to the output table:

```sh
taf-cpc2 -i transcripts.fa -o cpc2-with-orf --ORF
```

The explicit command-mode form is also available:

```sh
taf-cpc2 CPC2.py -i transcripts.fa -o cpc2-result
```

Because this is a command-mode TAFFISH tool, the first non-option argument is
the executable to run inside the container. For normal CPC2 prediction, the
shorthand form works well because CPC2 options begin with `-`:

```sh
taf-cpc2 -i transcripts.fa -o cpc2-result
```

Use `CPC2.py` explicitly when showing upstream help or when you want the
command line to visibly match the bundled upstream executable:

```sh
taf-cpc2 CPC2.py -h
```

The standalone release reports `CPC2.py 0.1` from its internal `--version`
option. The packaged upstream release is still CPC2 standalone 1.0.1; use
`taf-cpc2 --version` for the TAFFISH package version.

### TAFFISH help

```sh
taf-cpc2-v1.0.1-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/cpc2/1.0.1-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

### Input And Output

The standalone `CPC2.py` command accepts transcript sequences in FASTA format:

```text
>transcript1
ATGGCCATTGTAATGGGCCGCTGAAAGGGTGCCCGATAG
```

The result is a tab-delimited table. Default columns are:

```text
#ID transcript_length peptide_length Fickett_score pI ORF_integrity coding_probability label
```

With `--ORF`, CPC2 adds the `ORF_Start` column before `coding_probability`.

The CPC2 web server documents additional web-only input conveniences and
evidence views. This TAFFISH app packages the standalone command-line release,
so the supported local interface is `CPC2.py` on FASTA input.

## Technical Details

Release: [v1.0.1-r1](https://github.com/taffish/cpc2/tree/v1.0.1-r1) · [Package manifest](https://github.com/taffish/cpc2/blob/007aff10f8cc9a28d09046aaf16f34cb372a3f34/taffish.toml) · Image: `ghcr.io/taffish/cpc2:1.0.1-r1`

<details>
<summary>Package overview</summary>

TAFFISH wrapper for [CPC2](https://github.com/gao-lab/CPC2_standalone),
Coding Potential Calculator 2, a tool for classifying transcript coding
potential from sequence-intrinsic features.

This repository packages the CPC2 standalone Python 3 release 1.0.1 as a
TAFFISH tool app. It installs the official standalone source package, compiles
the bundled LIBSVM 3.18 tools expected by CPC2, and exposes the upstream
`CPC2.py` executable through the versioned `taf-cpc2` command.

</details>

<details>
<summary>Installation notes and alternatives</summary>

Install from the public TAFFISH Hub index:

```sh
taf update
taf install cpc2
```

Install the exact release:

```sh
taf install cpc2 1.0.1-r1
```

To test a local source checkout instead:

```sh
taf install --from .
```

</details>

<details>
<summary>Package</summary>

```text
name: cpc2
command: taf-cpc2
version: 1.0.1-r1
kind: tool
image: ghcr.io/taffish/cpc2:1.0.1-r1
```

</details>

<details>
<summary>Container</summary>

The container image is built from `docker/Dockerfile`. It starts from
`python:3.11-slim-bookworm`, downloads the official `v1.0.1` standalone
release from `gao-lab/CPC2_standalone`, compiles the bundled LIBSVM 3.18
source, and keeps the source layout expected by `CPC2.py`:

```text
/opt/cpc2/bin/CPC2.py
/opt/cpc2/bin/compress.py
/opt/cpc2/bin/seqio.py
/opt/cpc2/data/cpc2.model
/opt/cpc2/data/cpc2.range
/opt/cpc2/libs/libsvm/libsvm-3.18/svm-scale
/opt/cpc2/libs/libsvm/libsvm-3.18/svm-predict
```

The public `CPC2.py` command is a small launcher in `/usr/local/bin` that runs
`python /opt/cpc2/bin/CPC2.py`. This keeps `CPC2.py` on the normal container
`PATH` without replacing it with a symlink that would break its relative lookup
of `/opt/cpc2/data` and `/opt/cpc2/libs`.

The image includes these user-facing commands:

```text
CPC2.py
python
svm-scale
svm-predict
```

Runtime Python dependencies are installed as pinned wheels:

```text
biopython 1.85
numpy 1.26.4
six 1.16.0
```

The image is built and validated for:

```text
linux/amd64
linux/arm64
```

</details>

<details>
<summary>Smoke Checks</summary>

The TAFFISH metadata declares a Docker smoke check:

```text
exist: CPC2.py, python, svm-scale, svm-predict
test:  the packaged source version marker is 1.0.1
test:  upstream help is available
test:  the upstream internal version command reports CPC2.py 0.1
test:  Python imports Bio, numpy, six, seqio, and compress
test:  CPC2 model and range files are present
test:  a tiny FASTA prediction creates a non-empty result table
test:  --ORF creates a result table with the ORF_Start column
```

During TAFFISH Hub indexing, this smoke metadata verifies that the published
image exposes the expected command surface, keeps CPC2's model and LIBSVM
layout intact, and can run a minimal local coding-potential prediction.

</details>

<details>
<summary>Maintainer Notes</summary>

Useful checks before publishing:

```sh
taf check
taf publish --release --dry-run
docker build -t ghcr.io/taffish/cpc2:1.0.1-r1 -f docker/Dockerfile .
docker build --platform linux/amd64 -t ghcr.io/taffish/cpc2:1.0.1-r1-amd64-test -f docker/Dockerfile .
docker build --platform linux/arm64 -t ghcr.io/taffish/cpc2:1.0.1-r1-arm64-test -f docker/Dockerfile .
docker run --rm ghcr.io/taffish/cpc2:1.0.1-r1 CPC2.py -h
```

After a local `taf build`, keep only `target/.gitkeep` under `target/`
before handoff or publication. By default, `taf publish` publishes the source
without building a wrapper.

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: GPL-3.0-only.

### Upstream

- Project: CPC2 standalone
- Repository: <https://github.com/gao-lab/CPC2_standalone>
- Release: <https://github.com/gao-lab/CPC2_standalone/releases/tag/v1.0.1>
- Web server: <https://cpc2.gao-lab.org/>
- Bioconda recipe: <https://bioconda.github.io/recipes/cpc2/README.html>
- Upstream license: GPL-3.0-only
- Primary citation: Kang et al. 2017, doi:10.1093/nar/gkx428,
  PMID:28521017

### Packaging and third-party terms

The repository wrapper files are licensed under Apache-2.0. Upstream CPC2
standalone is distributed under GPL-3.0-only, and third-party runtime
components are distributed under their own upstream licenses.

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
