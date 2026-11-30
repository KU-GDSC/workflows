# Release Notes

## Release v1.0.1

This bug fix corrects the syntax of publish statements for most modules, to
reflect changes in the Nextflow v26 strict syntax. Some changes introduced
in release v1.0.0 resulted in files not getting properly copied to the
output directory when the workflow completed, and this bug fix corrects
that error.

This should not impact the output of any workflow, based on testing 
with simulated data.

## Release v1.0.0

This major release updates the syntax of all modules, workflows, and configs
for compliance with the Nextflow v26 strict syntax. This required some 
refactoring of the majority of the codebase, although these changes should
not impact the output of any workflow based on testing.

**Note:** This release breaks backwards compatibility with Nextflow v23.04.3
(the previously tested minimum version requirement), and
so the minimum version for these workflows has been updated to v24.10.3.

A summary of changes:

- All workflow logic is contained within the `workflow{}` block.
- Explicit closures have replaced implicit closures in all cases.
- Module resource specification has been harmonized to remove the now deprecated
use of "="
- `include` statements must now be static, so workflows can no longer
be conditionally loaded and all workflows and modules must be loaded at launch.
- The use of the `$projectDir` and `$workDir` variables have been largely
replaced in favor of relative paths. There remain some (non-critical) exceptions
that will be addressed in future patches.

## Release v0.2.0

Minor release adds testing of workflows using [nf-test](https://www.nf-test.com/).
Tests for all workflows are in the `tests/` directory. Workflows were slightly 
refactored to add terminal workflow outputs (RSEM gene counts for RNA-seq and
Microbial RNA-seq, genotype variant tables for WGS). This doesn't change
the behavior of the workflow for actual use, but it allows for snapshots
to be captured as MD5 hashes for these files. This allows for easy testing of
all workflows to ensure that no unintended changes to terminal output result
from future patches or updates.

### Workflows Added:

N/A

### Subworkflows Added:

N/A

### Modules Added:

N/A

### Tests Added:

1. tests/workflows/microbial_rnaseq.nf.test
1. tests/workflows/rnaseq.nf.test
1. tests/workflows/wgs.nf.test

### Workflows Changes:

1. workflows/microbial_rnaseq.nf
1. workflows/rnaseq.nf
1. workflows/wgs.nf

### Subworkflows Changed:

N/A

### Modules Changed:

N/A

### Tests Changed:

N/A

## Release v0.1.8

Minor release to address a few bugs related to single-end FASTQ
input and/or uncompressed FASTQ input.

Additionally, harmonized WGS config with other workflows to use
compressed FASTQ as default input type
(can still be modified to uncompressed via --extension).


### Workflows Added:

N/A

### Subworkflows Added:

N/A

### Modules Added:

N/A

### Workflows Changes:

N/A

### Subworkflows Changed:

N/A

### Modules Changed:

1. modules/bwa/bwa_mem.nf
1. modules/fastp/fastp/nf
1. modules/gatk/gatk_variantstotable.nf
1. modules/utility_modules/get_contig_names.nf


## Release v0.1.7

Minor release to address issues Nextflow v26. This version
sets "strict" syntax parsing by default, which breaks
many previously accepted design patterns. A subsequent 
major release of these pipelines will be necessary to 
make them compatible with Nextflow v26. In the meantime, 
users should use a version of Nextflow between 23.04.3
and 25.10.4

### Workflows Added:

N/A

### Subworkflows Added:

N/A

### Modules Added:

N/A

### Workflows Changes:

N/A

### Subworkflows Changed:

N/A

### Modules Changed:

N/A

## Release v0.1.6

Minor release to address issues with WGS workflows failing to
complete with very large input data. Increased resource requests for
FASTQ filtering and mapping steps

### Workflows Added:

N/A

### Subworkflows Added:

N/A

### Modules Added:

N/A

### Workflows Changes:

N/A

### Subworkflows Changed:

N/A

### Modules Changed:

1. modules/bwa/bwa_mem.nf
1. modules/fastp/fastp.nf

## Release v0.1.5

Another minor release to address issues with GATK 4.2.2.0 container
core dumps in WGS pipeline with error code 245. Here I add the
java flag -UseCRC32Intrinsics, which based on testing has helped
address these sporadic core dumps.

### Workflows Added:

N/A

### Subworkflows Added:

N/A

### Modules Added:

N/A

### Workflows Changes:

N/A

### Subworkflows Changed:

N/A

### Modules Changed:

1. modules/picard/picard_collectalignmentsummarymetrics.nf
1. modules/picard/picard_collectwgsmetrics.nf
1. modules/picard/picard_markduplicates.nf
1. modules/picard/picard_sortsam.nf

## Release v0.1.4

Minor release to increase memory for Picard SortSam to address
Out of Memory error in WGS pipeline runs

### Workflows Added:

N/A

### Subworkflows Added:

N/A

### Modules Added:

N/A

### Workflows Changes:

N/A

### Subworkflows Changed:

N/A

### Modules Changed:

1. modules/picard/picard_sortsam.nf


## Release v0.1.3

Minor release to correct a typo in a container URL

### Workflows Added:

N/A

### Subworkflows Added:

N/A

### Modules Added:

N/A

### Workflows Changes:

N/A

### Subworkflows Changed:

N/A

### Modules Changed:

1. modules/utility_modules/read_groups.nf

## Release v0.1.2

Modified behavior of the RNA-seq --strandedness parameter to skip strand detection
if --strandedness is set to 'non_stranded', 'forward_stranded', or 'reverse_stranded'
and just accept those values instead

### Workflows Added:

N/A

### Subworkflows Added:

N/A

### Modules Added:

N/A

### Workflows Changes:

N/A

### Subworkflows Changed:

N/A

### Modules Changed:

1. modules/python/python_check_strandedness.nf

## Release v0.1.1

### Workflows Added:

N/A

### Subworkflows Added:

N/A

### Modules Added:

N/A

### Workflows Changes:

N/A

### Subworkflows Changed:

N/A

### Modules Changed:

1. rsem/rsem_calculate_expression.nf

## Release v0.1.0

### Workflows Added:

1. RNA-seq
1. Microbial RNA-seq
1. Whole-genome sequence variant calling

### Subworkflows Added:

1. RNA-seq index generation
1. Microbial RNA-seq index generation
1. WGS index generation

### Modules Added:

1. bcftools/bcftools_concat.nf
1. bcftools/bcftools_mpileup_interval.nf
1. bwa/bwa_index.nf
1. bwa/bwa_mem.nf
1. fastp/fastp.nf
1. fastqc/fastqc.nf
1. gatk/gatk_indexfeaturefile.nf
1. gatk/gatk_variantfiltration.nf
1. gatk/gatk_variantstotable.nf
1. kallisto/kallisto_index.nf
1. multiqc/multiqc.nf
1. picard/picard_addorreplacereadgroups.nf
1. picard/picard_collectalignmentmetrics.nf
1. picard/picard_collectrnaseqmetrics.nf
1. picard/picard_collectwgsmetrics.nf
1. picard/picard_createsequencedictionary.nf
1. picard/picard_markduplicates.nf
1. picard/picard_reordersam.nf
1. picard/picard_sortsam.nf
1. python/python_check_strandedness.nf
1. rsem/rsem_calculate_expression.nf
1. rsem/rsem_preparereference.nf
1. samtools/samtools_faidx.nf
1. ucsc_gtftogenepred.nf
1. utility_modules/aggregate_stats_rna.nf
1. utility_modules/bundle_bams.nf
1. utility_modules/concatenate_reads_pe.nf
1. utility_modules/concatenate_reads_se.nf
1. utility_modules/generate_rrna_intervals.nf
1. utility_modules/get_contig_names.nf
1. utility_modules/get_read_length.nf
1. utility_modules/merge_rsem_counts.nf
1. utility_modules/parse_rnasseq_indices.nf
1. utility_modules/read_groups.nf

### Workflow Changes:

N/A

### Subworkflow Changes:

N/A

### Module Changes:

N/A
