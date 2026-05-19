taf-freebayes 1.3.10-r2

TAFFISH wrapper for freebayes, a haplotype-based Bayesian small-variant caller
for BAM or CRAM alignments.

Usage:
  taf-freebayes [TAF-APP-OPTION]
  taf-freebayes [FREEBAYES-CMD] [FREEBAYES-ARGS...]
  taf-freebayes [FREEBAYES-OPTION] [FREEBAYES-ARGS...]

TAF app options:
  -h, --help       Show this help text
  -v, --version    Show package and command version
  --compile        Print generated shell code instead of running it
  --               Stop parsing TAFFISH wrapper options

Help and version:
  taf-freebayes -- --version
  taf-freebayes -- --help
  taf-freebayes freebayes --version
  taf-freebayes freebayes --help

Examples:
  taf-freebayes freebayes -f ref.fa sample.bam > calls.vcf
  taf-freebayes -- -f ref.fa sample.bam > calls.vcf
  taf-freebayes freebayes -f ref.fa -r chr1:100000-200000 sample.bam > chr1.vcf
  taf-freebayes freebayes -f ref.fa --ploidy 4 --min-alternate-fraction 0.05 sample.bam > pooled.vcf
  samtools view -b filtered.sam | taf-freebayes freebayes --stdin -f ref.fa > calls.vcf
  taf-freebayes fasta_generate_regions.py ref.fa.fai 100000 > regions.txt
  taf-freebayes freebayes-parallel regions.txt 8 -f ref.fa sample.bam > calls.vcf
  cat input.bam | taf-freebayes bamleftalign -f ref.fa -c > leftaligned.bam
  taf-freebayes freebayes -f ref.fa sample.bam | taf-freebayes vcffilter -f "QUAL > 20" > filtered.vcf

Common options:
  -f, --fasta-reference       Reference FASTA
  -r, --region                Target region
  -t, --targets               Limit to targets in BED or VCF form
  -L, --bam-list              File with one BAM path per line
  --stdin                     Read BAM input from stdin
  --ploidy                    Sample ploidy
  -F, --min-alternate-fraction
  -C, --min-alternate-count
  --pooled-discrete, --pooled-continuous, --genotype-qualities

Included helpers:
  freebayes, bamleftalign, freebayes-parallel, fasta_generate_regions.py,
  coverage_to_regions.py, vcffirstheader, vcffilter, vcfstreamsort, vcfuniq,
  vcfallelicprimitives, samtools, bgzip, and tabix.

Notes:
  The clearest command-mode form is taf-freebayes freebayes ...
  If the first argument is a freebayes option, TAFFISH forwards it to freebayes.
  Inputs should normally be sorted and indexed BAM/CRAM files. Alignment,
  sorting, read groups, duplicate marking, and heavy preprocessing are outside
  this app. freebayes emits VCF on stdout; redirect stdout to save calls.
  freebayes-parallel depends on GNU parallel, vcfstreamsort, and vcfuniq, which
  are included. CRAM workflows may require reference FASTA configuration.

Container:
  image: ghcr.io/taffish/freebayes:1.3.10-r2
  platforms: linux/amd64, linux/arm64

Upstream:
  source:  https://github.com/freebayes/freebayes
  release: v1.3.10
  license: MIT
  citation: Garrison and Marth 2012, doi:10.48550/arXiv.1207.3907
