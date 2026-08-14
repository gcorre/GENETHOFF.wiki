# Folder structure
Upon pipeline completion & if `'clean_intermediates_files: 'FALSE'`, your folder should now look like (test dataset provided in ./test) :

``` latex
My_folder/
├── 00-demultiplexing
│   ├── VEGFA_s1_K562_neg_I3.fastq.gz
│   ├── VEGFA_s1_K562_neg_R1.fastq.gz
│   ├── VEGFA_s1_K562_neg_R2.fastq.gz
│   ├── VEGFA_s1_K562_pos_I3.fastq.gz
│   ├── VEGFA_s1_K562_pos_R1.fastq.gz
│   └── VEGFA_s1_K562_pos_R2.fastq.gz
├── 02-filtering
│   ├── VEGFA_s1_K562_neg_R1.UMI.ODN.trimmed.filtered.fastq.gz
│   ├── VEGFA_s1_K562_neg_R2.UMI.ODN.trimmed.filtered.fastq.gz
│   ├── VEGFA_s1_K562_pos_R1.UMI.ODN.trimmed.filtered.fastq.gz
│   └── VEGFA_s1_K562_pos_R2.UMI.ODN.trimmed.filtered.fastq.gz
├── 03-align
│   ├── VEGFA_s1_K562_neg_R2rescued.UMI.ODN.trimmed.filtered.sorted.bam
│   ├── VEGFA_s1_K562_neg_R2rescued.UMI.ODN.trimmed.filtered.sorted.bam.bai
│   ├── VEGFA_s1_K562_neg.UMI.ODN.trimmed.filtered.sorted.filtered.bam
│   ├── VEGFA_s1_K562_neg.UMI.ODN.trimmed.filtered.sorted.filtered.bam.bai
│   ├── VEGFA_s1_K562_neg.UMI.ODN.trimmed.filtered.sortedName.filtered.bam
│   ├── VEGFA_s1_K562_pos_R2rescued.UMI.ODN.trimmed.filtered.sorted.bam
│   ├── VEGFA_s1_K562_pos_R2rescued.UMI.ODN.trimmed.filtered.sorted.bam.bai
│   ├── VEGFA_s1_K562_pos.UMI.ODN.trimmed.filtered.sorted.filtered.bam
│   ├── VEGFA_s1_K562_pos.UMI.ODN.trimmed.filtered.sorted.filtered.bam.bai
│   └── VEGFA_s1_K562_pos.UMI.ODN.trimmed.filtered.sortedName.filtered.bam
├── 04-IScalling
│   ├── VEGFA_s1_K562_neg_R2rescued.reads_per_UMI_per_IS.bed
│   ├── VEGFA_s1_K562_neg.reads_per_UMI_per_IS.bed
│   ├── VEGFA_s1_K562_neg.reads_per_UMI_per_IS_corrected.bed
│   ├── VEGFA_s1_K562_pos_R2rescued.reads_per_UMI_per_IS.bed
│   ├── VEGFA_s1_K562_pos.reads_per_UMI_per_IS.bed
│   └── VEGFA_s1_K562_pos.reads_per_UMI_per_IS_corrected.bed
├── 05-Report
│   ├── VEGFA_s1_K562_neg.stat
│   ├── VEGFA_s1_K562_neg_summary.csv
│   ├── VEGFA_s1_K562_neg_summary_grna.csv
│   ├── VEGFA_s1_K562_pos.stat
│   ├── VEGFA_s1_K562_pos_summary.csv
│   └── VEGFA_s1_K562_pos_summary_grna.csv
├── 06-offPredict
│   └── GRCh38_GGGTGGGGGGAGTTTGCTCC_NGG_3.csv
├── configuration.yml
├── logs
│   ├── demultiplexing_i1_R1.log
│   ├── VEGFA_s1_K562_neg.filter.log
│   ├── VEGFA_s1_K562_neg_R1.odn.log
│   ├── VEGFA_s1_K562_neg_R1.UMI.log
│   ├── VEGFA_s1_K562_neg_R2rescued.UMI.ODN.trimmed.filtered.align.log
│   ├── VEGFA_s1_K562_neg_R2.UMI.log
│   ├── VEGFA_s1_K562_neg.trailing.log
│   ├── VEGFA_s1_K562_neg.UMI.ODN.trimmed.filtered.align.log
│   ├── VEGFA_s1_K562_pos.filter.log
│   ├── VEGFA_s1_K562_pos_R1.odn.log
│   ├── VEGFA_s1_K562_pos_R1.UMI.log
│   ├── VEGFA_s1_K562_pos_R2rescued.UMI.ODN.trimmed.filtered.align.log
│   ├── VEGFA_s1_K562_pos_R2.UMI.log
│   ├── VEGFA_s1_K562_pos.trailing.log
│   └── VEGFA_s1_K562_pos.UMI.ODN.trimmed.filtered.align.log
├── results
│   ├── report-files
│   │   ├── ... truncated
│   ├── report.rdata
│   ├── test_dataset_report_files
│   │   └── ... truncated
│   ├── test_dataset_report.html
│   ├── test_dataset_report.pdf
│   ├── test_dataset_report.tex
│   └── test_dataset.xlsx
├── Retreive_example_dataset.txt
├── sampleInfo.csv
├── Undetermined_S0_L001_I1_001.fastq.gz
├── Undetermined_S0_L001_I2_001.fastq.gz
├── Undetermined_S0_L001_R1_001.fastq.gz
├── Undetermined_S0_L001_R2_001.fastq.gz
```

# Report

A general dynamic HTML report is generated. It summarizes all main QC and key features obtained from the run using graphical representations and tables.

An example is available in this repo at test_dataset/results/test_dataset_report.html

# reads fate tracking
Upon completion of the analysis, two files are generated in the logs/{sampleName} directory to facilitate read-level tracking throughout the pipeline:

* read_presence.tsv: Provides the fate of each individual read across all pipeline steps, indicating whether the read is retained or filtered at each stage.
* Read count summary file: Reports the total number of reads remaining after each pipeline step, offering a high-level overview of read progression through the workflow.

# Off-targets files

An Excel file containing all the OT information is created with a single tab per sample. This file includes numerous columns, some of which are particularly noteworthy. It lists all detected positions, even those without any gRNA matches. For each position, the file reports the total number of UMIs and reads, providing the same information for both positive and negative PCRs. Insertion sites are annotated to genes and oncogenes if they are defined in the configuration file. For OT sites with gRNA matches, a summary of INDELS and mismatchs positions is also provided.

Here is a description of the table header content:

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


