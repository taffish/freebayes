taf-freebayes 1.3.10-r1

TAFFISH wrapper for freebayes, a haplotype-based Bayesian variant caller for
small variants from BAM or CRAM alignments.

Usage:
  taf-freebayes [TAF-APP-OPTION]
  taf-freebayes [FREEBAYES-CMD] [FREEBAYES-ARGS...]
  taf-freebayes [FREEBAYES-OPTION] [FREEBAYES-ARGS...]

TAF app options:
  -h, --help       Show this help text
  -v, --version    Show package and command version
  --compile        Print generated shell code instead of running it
  --               Stop parsing TAFFISH wrapper options

Upstream option calls:
  taf-freebayes -- --version
  taf-freebayes -- --help
  taf-freebayes -- -f ref.fa sample.bam > calls.vcf

Upstream commands:
  taf-freebayes freebayes --version
  taf-freebayes freebayes --help
  taf-freebayes freebayes -f ref.fa sample.bam > calls.vcf

Recommended examples:
  taf-freebayes --version
  taf-freebayes freebayes --version
  taf-freebayes freebayes -f ref.fa sample.bam > calls.vcf
  taf-freebayes freebayes -f ref.fa -r chr1:100000-200000 sample.bam > chr1.vcf
  taf-freebayes freebayes -f ref.fa --ploidy 4 --min-alternate-fraction 0.05 sample.bam > pooled.vcf
  samtools view -b filtered.sam | taf-freebayes freebayes --stdin -f ref.fa > calls.vcf
  taf-freebayes fasta_generate_regions.py ref.fa.fai 100000 > regions.txt
  taf-freebayes freebayes-parallel regions.txt 8 -f ref.fa sample.bam > calls.vcf
  cat input.bam | taf-freebayes bamleftalign -f ref.fa -c > leftaligned.bam
  taf-freebayes freebayes -f ref.fa sample.bam | taf-freebayes vcffilter -f "QUAL > 20" > filtered.vcf
  taf-freebayes vcfallelicprimitives -kg calls.vcf > primitive.vcf

Common freebayes options:
  -f, --fasta-reference       Reference FASTA
  -r, --region                Target region, such as chr1:1000-2000
  -t, --targets               Limit calling to targets in BED or VCF form
  -L, --bam-list              File containing one BAM path per line
  --stdin                     Read BAM input from stdin
  --ploidy                    Sample ploidy
  -F, --min-alternate-fraction
                              Minimum alternate allele fraction
  -C, --min-alternate-count   Minimum alternate observation count
  --pooled-discrete           Pooled-discrete model
  --pooled-continuous         Pooled-continuous model
  --genotype-qualities        Emit genotype qualities
  --report-monomorphic        Also report monomorphic sites
  --haplotype-length          Haplotype window length
  --haplotype-basis-alleles   Use candidate alleles from an indexed VCF
  --use-best-n-alleles        Limit candidate alleles for performance

Included helper commands:
  freebayes                   Main upstream variant caller
  bamleftalign                Left-align BAM alignments from stdin against a FASTA
  freebayes-parallel          Run freebayes over regions using GNU parallel
  fasta_generate_regions.py   Split a FASTA index into fixed-size regions
  coverage_to_regions.py      Generate regions from coverage information
  vcffirstheader              Keep the first VCF header in a stream
  vcffilter                   Filter VCF records
  vcfstreamsort               Streaming VCF sort
  vcfuniq                     Remove duplicate neighboring VCF records
  vcfallelicprimitives        Decompose complex alleles into primitive alleles
  samtools, bgzip, tabix      Common alignment/VCF support tools

Notes:
  - This command runs freebayes inside the TAFFISH container image.
  - The clearest command-mode form is taf-freebayes freebayes ...
  - taf-freebayes --help and taf-freebayes --version are handled by the
    TAFFISH command wrapper. Use taf-freebayes freebayes --version or
    taf-freebayes -- --version for the upstream freebayes version.
  - If the first argument is a freebayes option, taf-freebayes forwards it to
    freebayes, so taf-freebayes -f ref.fa sample.bam also works.
  - The common option list above is not exhaustive. The wrapper calls the
    upstream freebayes binary directly, so official freebayes command-line
    options can be used as upstream implements them.
  - Inputs should normally be sorted and indexed BAM/CRAM files. Use upstream
    or separate TAFFISH tools for alignment, sorting, read groups, duplicate
    marking, and other preprocessing.
  - freebayes emits VCF on stdout. Redirect stdout to save calls.
  - bamleftalign reads BAM data from stdin. Use -c when you want compressed BAM
    output that downstream tools can read as a normal .bam file.
  - freebayes-parallel depends on GNU parallel, vcfstreamsort, and vcfuniq;
    those hidden runtime tools are included in this image.
  - split_ref_by_bai_datasize.py is preserved under
    /opt/freebayes/share/freebayes/scripts, but it is not installed as a PATH
    command because it requires extra scientific Python dependencies.
  - CRAM workflows may require a reference FASTA and normal htslib reference
    configuration.
  - Input and output paths should be accessible from the current working
    directory or from mounted user paths.

Container:
  image: ghcr.io/taffish/freebayes:1.3.10-r1
  supported backends: apptainer, podman, docker
  supported platforms: linux/amd64, linux/arm64

Upstream:
  project: freebayes
  source:  https://github.com/freebayes/freebayes
  release: https://github.com/freebayes/freebayes/releases/tag/v1.3.10
  license: MIT
  citation: Garrison and Marth 2012
  doi: 10.48550/arXiv.1207.3907
