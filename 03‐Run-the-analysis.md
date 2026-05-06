## Expected folder structure

In order to start a run:

-   create a new directory in the installation folder and `cd` into.

-   Then :

    -   add the sample data sheet ([Prepare samples data sheet (SDS)](#prepare-samples-data-sheet-sds))

    -   add the configuration file ([Prepare the configuration file])

    -   for Multiplexed libraries, add the sequencing `undeterminded_R1/R2/I1/I2.fastq.gz` files or symblic link to the raw data.

> Input fastq files should respect the following structure from original paper :
>
> -   R1 : contains fragment sequence starting in gDNA
>
> -   R2: Starts with ODN sequence followed by gDNA sequence and potential trailing adaptor sequence
>
> -   i1 : Contains barcode 1 (usually 8 nucleotides)
>
> -   i2 : Contains barcode 2 and UMI sequence (usually 8 + 8 nucleotides)

Your folder architecture should look similar to :

``` bash
Path/to/GENETHOFF/
├── 00-pipeline/
├── 01-envs/
├── 02-resources/
├── 03-misc/
├── test_dataset/
├── My/folder/
    ├── configuration.yml
    ├── sampleInfo.csv
    ├── undertermined_R1.fastq.gz
    ├── undertermined_R2.fastq.gz
    ├── undertermined_I1.fastq.gz
    └── undertermined_I2.fastq.gz
```

From inside your analysis folder, run the command below after adjusting for number of CPU (-j) :

``` bash
snakemake -s ../00-pipeline/genethOFF.snakemake \
  -j 24 \
  -k \
  --use-conda \ 
  --report-after-run --report runtime_report.html  \
  -n
    
# remove the -n argument to start the pipeline
```

Each rule takes a maximum of 6 threads (alignment, trimming) to speed up the data processing. Set `-j` as a multiple of 6 to process 2 (12threads) , 3 (18 threads) ... samples in parallel.

``` bash
## usefull snakemake arguments 
# see https://snakemake.readthedocs.io/en/stable/executing/cli.html#all-options

--quiet
--notemp # keep all intermediate files
--rerun-trigger {code,input,mtime,params,software-env} 
--rerun-incomplete

 --filegraph | sed -n '/digraph/,$p' | dot -Tpdf > dag_files.pdf #DAG representation of workflow
 --rulegraph | sed -n '/digraph/,$p' | dot -Tpdf > dag_rules.pdf 
```

# Output

If everything goes well, the pipeline should end successfully :

``` latex
Workflow finished, no error
 _____________
< You rock baby !! >
 -------------
        \   ^__^
         \  (♥♥)\_______
            (__)\       )\/\
                ||----w |
                ||     ||
```

Otherwise, an error will be raised and the origine of the problem reported by snakemake:

``` latex
< Houston, we have a problem >
 ----------------------------
       \   \_______
 v__v   \  \   O   )
 (xx)      ||----w |
 (__)      ||     ||  \/\
```

Upon pipeline completion & if `'clean_intermediates_files: 'FALSE'`, your folder should now look like (test dataset provided in ./test) :

``` latex
my_folder_name/
├── 00-demultiplexing
├── 01-trimming
├── 02-filtering
│   ├── VEGFA_s1_K562_neg_R1.UMI.ODN.trimmed.filtered.fastq.gz
│   ├── VEGFA_s1_K562_neg_R2.UMI.ODN.trimmed.filtered.fastq.gz
│   ├── VEGFA_s1_K562_pos_R1.UMI.ODN.trimmed.filtered.fastq.gz
│   └── VEGFA_s1_K562_pos_R2.UMI.ODN.trimmed.filtered.fastq.gz
├── 03-align
│   ├── VEGFA_s1_K562_neg_R1.UMI.ODN.trimmed.unmapped.fastq.gz
│   ├── VEGFA_s1_K562_neg_R2rescued.UMI.ODN.trimmed.filtered.sorted.bam
│   ├── VEGFA_s1_K562_neg_R2rescued.UMI.ODN.trimmed.filtered.sorted.bam.bai
│   ├── VEGFA_s1_K562_neg_R2.UMI.ODN.trimmed.unmapped.fastq.gz
│   ├── VEGFA_s1_K562_neg.UMI.ODN.trimmed.filtered.sorted.filtered.bam
│   ├── VEGFA_s1_K562_neg.UMI.ODN.trimmed.filtered.sorted.filtered.bam.bai
│   ├── VEGFA_s1_K562_pos_R1.UMI.ODN.trimmed.unmapped.fastq.gz
│   ├── VEGFA_s1_K562_pos_R2rescued.UMI.ODN.trimmed.filtered.sorted.bam
│   ├── VEGFA_s1_K562_pos_R2rescued.UMI.ODN.trimmed.filtered.sorted.bam.bai
│   ├── VEGFA_s1_K562_pos_R2.UMI.ODN.trimmed.unmapped.fastq.gz
│   ├── VEGFA_s1_K562_pos.UMI.ODN.trimmed.filtered.sorted.filtered.bam
│   └── VEGFA_s1_K562_pos.UMI.ODN.trimmed.filtered.sorted.filtered.bam.bai
├── 04-IScalling
│   ├── VEGFA_s1_K562_neg.cluster_slop.bed
│   ├── VEGFA_s1_K562_neg.cluster_slop.fa
│   ├── VEGFA_s1_K562_neg_R2rescued.reads_per_UMI_per_IS.bed
│   ├── VEGFA_s1_K562_neg.reads_per_UMI_per_IS.bed
│   ├── VEGFA_s1_K562_neg.reads_per_UMI_per_IS_corrected.bed
│   ├── VEGFA_s1_K562_neg.UMIs_per_IS_in_Cluster.bed
│   ├── VEGFA_s1_K562_pos.cluster_slop.bed
│   ├── VEGFA_s1_K562_pos.cluster_slop.fa
│   ├── VEGFA_s1_K562_pos_R2rescued.reads_per_UMI_per_IS.bed
│   ├── VEGFA_s1_K562_pos.reads_per_UMI_per_IS.bed
│   ├── VEGFA_s1_K562_pos.reads_per_UMI_per_IS_corrected.bed
│   └── VEGFA_s1_K562_pos.UMIs_per_IS_in_Cluster.bed
├── 05-Report
│   ├── VEGFA_s1_K562_neg.rdata
│   ├── VEGFA_s1_K562_neg.stat
│   ├── VEGFA_s1_K562_pos.rdata
│   └── VEGFA_s1_K562_pos.stat
├── 06-offPredict
│   └── GRCh38_GGGTGGGGGGAGTTTGCTCC_NGG_3.csv
├── configuration.yml
├── logs
│   ├── demultiplexing_R1.log
│   ├── demultiplexing_R2.log
│   ├── VEGFA_s1_K562_neg.filter.log
│   ├── VEGFA_s1_K562_neg.odn.log
│   ├── VEGFA_s1_K562_neg_R2rescued.UMI.ODN.trimmed.filtered.align.log
│   ├── VEGFA_s1_K562_neg.trailing.log
│   ├── VEGFA_s1_K562_neg.UMI.log
│   ├── VEGFA_s1_K562_neg.UMI.ODN.trimmed.filtered.align.log
│   ├── VEGFA_s1_K562_pos.filter.log
│   ├── VEGFA_s1_K562_pos.odn.log
│   ├── VEGFA_s1_K562_pos_R2rescued.UMI.ODN.trimmed.filtered.align.log
│   ├── VEGFA_s1_K562_pos.trailing.log
│   ├── VEGFA_s1_K562_pos.UMI.log
│   └── VEGFA_s1_K562_pos.UMI.ODN.trimmed.filtered.align.log
├── results
│   ├── report-files
│   │   ├── VEGFA_s1_K562_neg_offtargets_dynamic_files
│   │   │   ├── .... truncated
│   │   ├── VEGFA_s1_K562_neg_offtargets_dynamic.html
│   │   ├── VEGFA_s1_K562_neg_offtargets.html
│   │   ├── VEGFA_s1_K562_pos_offtargets_dynamic_files
│   │   │   ├── .... truncated
│   │   ├── VEGFA_s1_K562_pos_offtargets_dynamic.html
│   │   └── VEGFA_s1_K562_pos_offtargets.html
│   ├── report.rdata
│   ├── test_report.html
│   ├── VEGFA_s1_K562_neg_summary.xlsx
│   └── VEGFA_s1_K562_pos_summary.xlsx
├── sampleInfo.csv
├── test_datasheet.csv
└── test_datasheet.xlsx
```

## Report

A general report is generated. It summarizes all main QC and key features obtained from the run using graphical representations and tables.

An [example](https://raw.githack.com/gcorre/GENETHOFF/refs/heads/master/test_dataset/results/test_report.html) is available in the `./test_dataset/results` folder

## Off-targets files

For each sample, an Excel file containing all the OT information is created. This file includes numerous columns, some of which are particularly noteworthy. It lists all detected positions, even those without any gRNA matches. For each position, the file reports the total number of UMIs and reads, providing the same information for both positive and negative PCRs. Insertion sites are annotated to genes and oncogenes if they are defined in the configuration file. For OT sites with gRNA matches, a summary of INDELS and mismatchs positions is also provided.

Here is the data formatted into a markdown table:

| Index | Header value | Description |
|----|----|----|
| 1 | Chromosome | Chromosome ID where cluster is located |
| 2 | Start_cluster | Genomic coordinates of the cluster |
| 3 | end_cluster |  |
| 4 | ClusterID | ID of cluster |
| 5 | MedianMAPQ_cluster | Median of MAPQ score for alignments in the cluster [0, 42] |
| 6 | N_IS_cluster | Number of unique cut positions in the cluster [1, +inf] |
| 7 | N_orientations_cluster | Number of ODN integration orientation in the cluster [1, 2] |
| 8 | N_orientation_PCR | Number of PCR orientation detected in the cluster [1, 2] |
| 9 | N_UMI_cluster | Sum of UMIs for all sites in the cluster [1, +inf] |
| 10 | N_reads_cluster | Sum of reads for all sites in the cluster [1, +Inf] |
| 11 - 20 |  | Same as 5-10, broken down by PCR orientation |
| 21 | Sequence_window | Nucleotide sequence of the cluster |
| 22 | grna_orientation | Strand the gRNA sequence is matched [Watson, crick] |
| 23 | Seq_gDNA | Sequence of the gDNA matching the gRNA |
| 24 | Seq_gRNA | Sequence of the gRNA |
| 25 | Alignment | Pairwise alignment representation between gRNA and gDNA |
| 26-27 | Gibbs hybridization | Efficacy and dG_0 |
| 28 | GC_content | GC% of the gDNA sequence matched |
| 29 | Alignment_score | Alignment score for pairwise alignment of gRNA & gDNA |
| 30 | Identity_pct | \% identity between gRNA & gDNA sequences |
| 31 | N_edits | Total number of Edit in the alignment (mismatches + indels) |
| 32 | mismatches_position_gRNA | Position of mismatches in the gRNA |
| 33 | \- |  |
| 34 | N_indels | Number of indels in the pairwise alignment |
| 35 | Insertion_length | Total length of insertions in the pairwise alignment |
| 36 | Start_insertion | Start, end and width of each insertion in the pairwise alignment |
| 37 | End_insertion |  |
| 38 | Width_insertion |  |
| 39 - 43 |  | Start, end and width of each deletion in the pairwise alignment |
| 44 | Pam_gDNA | PAM sequence identified in gDNA |
| 45 | Pam_gRNA | Theoretical PAM sequence (sample datasheet) |
| 46 | Pam_side | Which side is the PAM located (sample datasheet) [5, 3] |
| 47 | PAM_indel_count | Number of indels in the PAM sequence |
| 48 | PAM_indel_pos | Position of indels in the PAM sequence |
| 49 | Cut_gRNA_alignment | Theoretical cut site from pairwise alignment and offset (sample datasheet) |
| 50 | Start_IS | Genomic Position, abundance and relative abundance of the most abundant cut site in the cluster |
| 51 | Count_UMI |  |
| 52 | UMI_proportion |  |
| 53 | Cut_modal_position | Cut site with the higher UMI counts in the cluster |
| 54 | gRNA | gRNA sequence (sample datasheet) |
| 55 | gRNA_name | gRNA name (sample datasheet) |
| 56 | Gene_ensemblID | Gene ID, symbol, type and position (Intron, Exon) for intragenic cut sites |
| 57 | Symbol |  |
| 58 | Gene_type |  |
| 59 | Position |  |
| 60 | Onco_annotation | Annotation with user defined oncogene |
| 61 | Best | Is cluster the best candidate relative to number of edits |
| 62 | Relative_abundance | Relative abundance of cluster among all clusters |
| 63 | Rank | Rank of cluster (by decreasing relative abundance) |
| 64 | Predicted | Was position predicted? |
| 65 | bulge | If indels are present, do they form gRNA or gDNA bulge, or both |

# Pipeline step-by-step explanations

## Demultiplexing

**Tool** : cutadapt

Undetermined fastq files are demultiplexed to `sampleName` fastq files according to barcodes present in the sample data sheet.

-   i1 and i2 fastq files are concatenated to a single fastq file (i3)

-   R1 and R2 fastq are demultiplexed according to i1+i2 sequence present in i3 fastq files.

## ODN trimming:

**Tool** : cutadapt

The leading ODN sequence is remove from R2 reads according to the `method` defined in the sample data sheet for each sample.

Reads that **do not start** with the ODN sequence are discarded.

PCR orientation is automatically detected and added to read name for future processing:

``` yaml
@M02111:194:000000000-LT722:1:1101:15810:6788_positive
```

## UMI extraction

**Tool** : cutadapt

UMI is extracted from the I3 read generate before based on UMI pattern length defined in the configuration file.

UMI is added to reads name:

``` yaml
@M02111:194:000000000-LT722:1:1101:15810:6788_positive_GCTGTAGG
```

## Adaptor trimming:

**Tool** : cutadapt

The adaptor trailing sequences are trimmed from R1 and R2 reads respectively if present.

## Read filtering:

**Tool** : cutadapt

After trimming, only read pairs with **both** mates longer than a `minLength` defined in the configuration file are selected for alignment.

If the `rescue_R2` variable is set to `TRUE`, then R2 reads that are longer that `minLength` is a discrarded pair are rescued and processed as single-end reads.

## Genome alignment:

**Tools**: Bowtie2

Reference sequences are specified in the configuration file. Genome index is build if it does not already exist.

Trimmed reads pairs that passed the filtering steps are then aligned on the `reference genome` specified in the sample data sheet for each sample using the `aligner` specified in configuration file.

### Multi-hits management:

Multihits are reads with multiple possible equally good alignment positions in the genome. We choose to keep only a single random alignment for each read instead of reporting all possible positions.

Multihit alignments with low MAPQ score are discarded except if the Alignment score (AS tag) is equal to the score of the second best alignment score (XS tag) .

On the long run, if multi read arise from the same cuting site, they will distribute randomly to all sites (explain more).

## Cutting site calling:

**Tool** : bedtools and awk

Following alignment on the reference genome, nuclease cutting sites are extracted from the start position of R2 read alignment.

Reads that align at the same cutting site with the same UMI are aggregated together keeping track of total reads count.

## UMI correction:

**Tool** : R script

UMI sequences are corrected for potential sequencing error. UMI with less than n edits (hamming distance defined in the configuration file) are clustered together.

## Cut site clustering:

**Tool**: bedtools

Cut sites than fall in the same window of `ISbinWindow` defined in the configuration file are clustered together.

## gRNA match:

**Tool**: R script

For each cluster of cutting sites, the gRNA sequence defined in the sample data sheet for each sample is looked up in a window of +/- `slopSize` bp using the Swith-Watterman algorithm.

Gap tolerance can be accepted to detect bulges in gDNA or gRNA if the `tolerate_bulges` variable is set.

## Annotation of clusters:

**Tool** : R script

Clusters of cutting sites are annotated using the gtf file specified in the configuration file for each organism.

A first step prepare the annotation file to extract only gene and exons features.

A second step annotate clusters to gene and position relative to those genes (exon/intron). Multiple annotations may be present for each cluster and are all reported.

## Off target prediction:

**Tool** : SWOffinder

For each gRNA sequence, PAM sequence and each organism specified in the sample data sheet, a prediction of OTS is realized using the SWOffinder tool with edits and mismatches tolerance defined in the configuration file.

## Reporting:

A report is generated with main tables and graphical representations to better understand pipeline results.

# Troubleshooting

**Potential issues :**

Write permissions : In case of error, check that the user has read/write permission to the different reference/annotation files and working directory

Latex : If PDF report generation failed, check whether `tinytex` is correctly installed in R.

# References
