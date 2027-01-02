# freebayes

freebayes identifies SNPs, indels and other small variants in BAM or CRAM alignments and reports them in VCF format.

freebayes is developed by the [freebayes project](https://github.com/freebayes/freebayes). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `freebayes` · `1.3.10-r2`

📖 **Documentation** — Find installation instructions and package help on [TAFFISH Hub](https://taffish.github.io/en/apps/freebayes/1.3.10-r2/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/freebayes) and [GHCR](https://github.com/taffish/freebayes/pkgs/container/freebayes).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

**FreeBayes 1.3.10** includes the caller and supporting utilities. Select each program by name after the TAFFISH launcher.

- **Variant calling and alignment** include `freebayes`, `freebayes-parallel`, `bamleftalign` and `samtools`.
- **Region generation** uses `fasta_generate_regions.py` or `coverage_to_regions.py`.
- **VCF processing and indexing** include `vcffirstheader`, `vcfstreamsort`, `vcfuniq`, `vcffilter`, `vcfallelicprimitives`, `bgzip` and `tabix`.
- **Supplementary scripts** include `bgziptabix`, `generate_freebayes_region_scripts.sh` and `sam_add_rg.pl`. GNU `parallel` is also installed.

The image retains `split_ref_by_bai_datasize.py` under `/opt/freebayes/share/freebayes/scripts` for reference. It is outside `PATH` and cannot run as shipped because NumPy and SciPy are missing.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install freebayes 1.3.10-r2
```

## Quick Start

Provide `ref.fa` and the matching sorted, indexed `sample.bam`. Use a fresh `calls.vcf` path because the shell truncates it before the command runs.

```sh
taf-freebayes-v1.3.10-r2 freebayes -f ref.fa sample.bam > calls.vcf
```

Inspect `calls.vcf` for the VCF header and any reported variants.

## Usage

Show TAFFISH app help:

```sh
taf-freebayes --help
```

Show the TAFFISH package version:

```sh
taf-freebayes --version
```

Show the upstream freebayes version:

```sh
taf-freebayes freebayes --version
taf-freebayes -- --version
```

Show upstream command help:

```sh
taf-freebayes freebayes --help
taf-freebayes -- --help
```

Call variants from an indexed BAM file:

```sh
taf-freebayes freebayes -f ref.fa sample.bam > calls.vcf
```

The default command is also available when the first argument is an upstream
freebayes option:

```sh
taf-freebayes -f ref.fa sample.bam > calls.vcf
```

Call a specific region:

```sh
taf-freebayes freebayes -f ref.fa -r chr1:100000-200000 sample.bam > chr1.vcf
```

Call pooled or non-diploid samples by passing upstream options directly:

```sh
taf-freebayes freebayes \
  -f ref.fa \
  --ploidy 4 \
  --min-alternate-fraction 0.05 \
  sample.bam > pooled.vcf
```

Use stdin for a BAM stream:

```sh
samtools view -b filtered.sam | taf-freebayes freebayes --stdin -f ref.fa > calls.vcf
```

Generate regions and run the upstream parallel wrapper:

```sh
taf-freebayes fasta_generate_regions.py ref.fa.fai 100000 > regions.txt
taf-freebayes freebayes-parallel regions.txt 8 -f ref.fa sample.bam > calls.vcf
```

Left-align an existing BAM stream with the upstream helper:

```sh
cat input.bam | taf-freebayes bamleftalign -f ref.fa -c > leftaligned.bam
```

Filter or normalize VCF output with included vcflib tools:

```sh
taf-freebayes freebayes -f ref.fa sample.bam | taf-freebayes vcffilter -f "QUAL > 20" > filtered.vcf
taf-freebayes vcfallelicprimitives -kg calls.vcf > primitive.vcf
```

Because this is a command-mode TAFFISH tool, the first non-option argument is
the in-container command. For normal freebayes usage, naming the upstream
`freebayes` binary explicitly is the clearest form:

```sh
taf-freebayes freebayes -f ref.fa sample.bam > calls.vcf
taf-freebayes freebayes-parallel regions.txt 8 -f ref.fa sample.bam > calls.vcf
cat sample.bam | taf-freebayes bamleftalign -f ref.fa -c > leftaligned.bam
```

The `--` separator is useful for option-leading arguments sent to the default
`freebayes` command:

```sh
taf-freebayes -- --help
taf-freebayes -- --version
taf-freebayes -- -f ref.fa sample.bam > calls.vcf
```

This README lists common usage patterns, not the full upstream manual. The
TAFFISH wrapper calls the upstream `freebayes` command directly, so official
freebayes options are available as upstream implements them. Use the upstream
help for the complete option list:

```sh
taf-freebayes freebayes --help
```

### TAFFISH help

```sh
taf-freebayes-v1.3.10-r2 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/freebayes/1.3.10-r2/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

Typical inputs are sorted, indexed BAM or CRAM files and a matching reference FASTA. A BAM file list takes one path per line. Variant calls go to standard output in VCF format.

## Technical Details

Release: [v1.3.10-r2](https://github.com/taffish/freebayes/tree/v1.3.10-r2) · [Package manifest](https://github.com/taffish/freebayes/blob/735b484349234d20c65160b6c86b2c12d685f069/taffish.toml) · Image: `ghcr.io/taffish/freebayes:1.3.10-r2`

<details>
<summary>Package overview</summary>

TAFFISH wrapper for [freebayes](https://github.com/freebayes/freebayes), a
haplotype-based Bayesian variant caller for SNPs, indels, MNPs, and complex
small variants from BAM or CRAM alignments.

This repository packages upstream freebayes 1.3.10 as a TAFFISH tool app. It
builds the official `v1.3.10` source release in a Debian 12 container image and
exposes the upstream `freebayes` executable through the versioned
`taf-freebayes` command.

Release `1.3.10-r2` is a help-only TAFFISH update. It keeps the upstream
software, Dockerfile, runtime dependencies, smoke tests, and command behavior
unchanged from `1.3.10-r1`, and refreshes the terminal
`taf-freebayes --help` text.

</details>

<details>
<summary>Installation notes and alternatives</summary>

Install from the public TAFFISH Hub index:

```sh
taf update
taf install freebayes
```

Install the exact release:

```sh
taf install freebayes 1.3.10-r2
```

To test a local source checkout instead:

```sh
taf install --from .
```

</details>

<details>
<summary>Package</summary>

```text
name: freebayes
command: taf-freebayes
version: 1.3.10-r2
kind: tool
image: ghcr.io/taffish/freebayes:1.3.10-r2
```

</details>

<details>
<summary>Container</summary>

The container image is built from `docker/Dockerfile`. It starts from
`debian:12-slim`, downloads the upstream `v1.3.10` source archive from GitHub,
verifies source checksums, builds freebayes with Meson/Ninja, and installs the
runtime under `/opt/freebayes`.

The image includes these user-facing commands and helper tools:

```text
freebayes
bamleftalign
freebayes-parallel
fasta_generate_regions.py
coverage_to_regions.py
vcffirstheader
bgziptabix
generate_freebayes_region_scripts.sh
sam_add_rg.pl
vcfstreamsort
vcfuniq
vcffilter
vcfallelicprimitives
parallel
samtools
bgzip
tabix
python3
perl
```

`freebayes-parallel` calls GNU `parallel`, `vcfstreamsort`, and `vcfuniq`, so
the image includes `parallel` and Debian's `libvcflib-tools` package. This makes
the image larger than a minimal `freebayes`-only container, but keeps the
official parallel wrapper functional.

The upstream source tree, README, release notes, examples, and scripts are kept
under `/opt/freebayes/share/freebayes`. The script
`split_ref_by_bai_datasize.py` is preserved there but is not installed as a
PATH command because it requires extra scientific Python packages such as
NumPy/SciPy. Use `fasta_generate_regions.py` or `coverage_to_regions.py` for
the supported in-image region-generation paths, or run that heavier helper in a
separate Python environment.

This app intentionally does not bundle aligners, duplicate marking tools, or a
complete upstream preprocessing workflow. Prepare sorted/indexed BAM or CRAM
inputs with dedicated TAFFISH tools such as BWA, SAMtools, or other workflow
steps before running freebayes. CRAM workflows may require a reference FASTA and
normal htslib reference configuration.

The image is built and validated for:

```text
linux/amd64
linux/arm64
```

The TAFFISH metadata declares a Docker smoke check:

```text
exist: freebayes, bamleftalign, freebayes-parallel, region helper scripts,
       vcflib tools, GNU parallel, samtools, bgzip, tabix, python3, perl
test:  freebayes reports upstream version v1.3.10
test:  upstream freebayes help is available
test:  helper command help and minimal VCF header handling are available
test:  fasta_generate_regions.py can split a tiny FASTA index
test:  freebayes can call a tiny synthetic BAM against a tiny reference
test:  bamleftalign can process a tiny BAM
test:  freebayes-parallel can run a tiny one-region call path
```

During TAFFISH Hub indexing, this smoke metadata verifies that the published
image exposes the expected command surface, reports the pinned upstream version,
includes the hidden runtime tools used by the parallel wrapper, and can run
representative local variant-calling paths. It does not benchmark sensitivity,
validate large cohort calling, download references, or exhaustively test every
upstream option.

Each smoke command is self-contained because the public index runs every
`[smoke].test` entry in a fresh temporary container. No smoke entry depends on
files created by an earlier entry.

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: MIT.

### Upstream

- Source: <https://github.com/freebayes/freebayes>
- Release: <https://github.com/freebayes/freebayes/releases/tag/v1.3.10>
- Upstream license: MIT
- Citation: Garrison and Marth 2012
- DOI: `10.48550/arXiv.1207.3907`

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
