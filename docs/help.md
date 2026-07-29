mothur 1.48.6-r1

Purpose:
  mothur is a command-line package for microbial community sequence analysis,
  including amplicon sequence processing, quality summaries, chimera checking,
  OTU/ASV-oriented workflows, taxonomy assignment, and ecological summaries.

Usage:
  taf-mothur --run get.current
  taf-mothur --run help
  taf-mothur --run summary.seqs help
  taf-mothur --run summary.seqs fasta=reads.fasta
  taf-mothur --batch commands.batch
  taf-mothur commands.batch

Safe command adapter:
  Use --run COMMAND [key=value ...] for simple mothur commands:
    taf-mothur --run summary.seqs fasta=reads.fasta
    taf-mothur --run make.contigs file=stability.files processors=8
    taf-mothur --run unique.seqs fasta=reads.fasta

  The adapter builds the mothur command string inside the container, avoiding
  shell problems with #, parentheses, and commas in compiled TAFFISH scripts.

Batch files:
  Put complex mothur syntax, multiple commands, comments, spaces, or unusual
  parameter values in a mothur batch file, then run:
    taf-mothur --batch commands.batch

Runtime contents:
  mothur                  Default upstream command.
  taf-mothur-entrypoint   Thin TAFFISH-safe adapter for --run and --batch.
  vsearch                 Helper bundled in the image for mothur commands.
  uchime                  Helper bundled in the image for mothur commands.

Command-mode note:
  This TAFFISH app intentionally uses command_mode=false. mothur raw command
  strings normally contain # and parentheses, which cannot be safely represented
  by plain ::*ARGV*:: in generated shell. Use --run or --batch instead.
  Direct calls like taf-mothur vsearch ... are not the supported interface.
  Use the separate taf-vsearch app when you need vsearch directly.

Inputs:
  FASTA/FASTQ files       Amplicon reads, contigs, representative sequences.
  count/name/group files  mothur metadata tables produced or consumed by steps.
  taxonomy references     User-supplied SILVA/RDP/UNITE/custom references.
  batch files             Project mothur command files, passed to mothur.

Key outputs:
  .summary files          Sequence length and ambiguity summaries.
  .unique.fasta/count     Dereplicated sequences and count tables.
  count/taxonomy tables   Tables used across mothur community workflows.
  mothur.*.logfile        Upstream command logs written by mothur.

Platform and resources:
  Built from official noReadline Linux release assets for linux/amd64 and
  linux/arm64. The portable app contract includes mothur, vsearch, and uchime.
  The upstream amd64 asset also includes SRA helper binaries; they are not part
  of the cross-platform smoke contract, and network download workflows should
  be handled explicitly by the user.

Boundaries:
  This app does not bundle production taxonomy databases or project references.
  It does not provide a new TAFFISH microbiome pipeline or choose mothur
  workflow defaults. Supply references and batch commands according to your
  project and the upstream mothur manual.
  Upstream 1.48.6 fixes pcr.seqs nomatch=keep so unmatched reads are retained.

Detailed documentation:
  https://mothur.org/wiki/mothur_manual/
  https://github.com/mothur/mothur
  https://github.com/mothur/mothur/releases/tag/v1.48.6

Wrapper options:
  taf-mothur --help       Show this TAFFISH help.
  taf-mothur --version    Show TAFFISH wrapper version.
  taf-mothur --compile    Compile the TAFFISH wrapper.

Notes:
  Smoke tests run offline on a tiny FASTA file and check --run, --batch,
  summary.seqs, unique.seqs, pcr.seqs nomatch=keep, vsearch, uchime, version
  binding, and libraries.
