taf-cpc2 1.0.1-r1

TAFFISH wrapper for CPC2, Coding Potential Calculator 2, for classifying
transcript coding potential from sequence-intrinsic features.

Usage:
  taf-cpc2 [TAF-APP-OPTION]
  taf-cpc2 [COMMAND] [ARGS...]
  taf-cpc2 -- [CPC2-OPTION] [CPC2-ARGS...]

TAF app options:
  -h, --help       Show this help text
  -v, --version    Show package and command version
  --compile        Print generated shell code instead of running it
  --               Stop parsing TAFFISH wrapper options

Upstream CPC2:
  taf-cpc2 CPC2.py -h
  taf-cpc2 -- -h
  taf-cpc2 -i transcripts.fa -o cpc2-result
  taf-cpc2 -i transcripts.fa -o cpc2-result -r
  taf-cpc2 -i transcripts.fa -o cpc2-result --ORF
  taf-cpc2 CPC2.py -i transcripts.fa -o cpc2-result

Bundled helper executables:
  taf-cpc2 python -c 'import Bio, numpy, six'
  taf-cpc2 svm-scale
  taf-cpc2 svm-predict

Common CPC2 options:
  -i FILE      Input transcript FASTA file
  -o PREFIX    Output prefix; CPC2 writes PREFIX.txt
  -r           Also check the reverse strand
  --ORF        Add the longest ORF start coordinate to the output table

Output:
  CPC2 writes a tab-delimited result table to PREFIX.txt.

  Default columns:
    #ID transcript_length peptide_length Fickett_score pI ORF_integrity coding_probability label

  With --ORF, CPC2 adds:
    ORF_Start

Notes:
  - This command runs CPC2 inside the TAFFISH container image.
  - The upstream executable is named CPC2.py. The default taf-cpc2 body also
    runs CPC2.py, so option-leading calls such as taf-cpc2 -i input.fa -o out
    are valid and convenient.
  - Because this is a command-mode TAFFISH tool, a first non-option argument
    is treated as an executable inside the container. Use taf-cpc2 CPC2.py ...
    when you want the explicit upstream executable form.
  - taf-cpc2 --help and taf-cpc2 --version are handled by the TAFFISH wrapper.
    The upstream internal version command reports CPC2.py 0.1 even though the
    packaged standalone release is 1.0.1.
  - CPC2.py locates its model files and bundled LIBSVM executables relative to
    its own install path. This image preserves the official standalone layout
    under /opt/cpc2 and exposes CPC2.py through a small /usr/local/bin launcher
    instead of a loose symlink.
  - This app packages the standalone command-line release. The CPC2 web server
    has additional web-only conveniences and evidence views that are not part
    of the local CPC2.py interface.

Container:
  image: ghcr.io/taffish/cpc2:1.0.1-r1
  supported backends: apptainer, podman, docker
  supported platforms: linux/amd64, linux/arm64

Upstream:
  project: CPC2 standalone
  repo:    https://github.com/gao-lab/CPC2_standalone
  release: https://github.com/gao-lab/CPC2_standalone/releases/tag/v1.0.1
  citation: Kang et al. 2017, doi:10.1093/nar/gkx428, PMID:28521017
