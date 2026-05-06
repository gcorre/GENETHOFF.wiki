In order to run the analysis, 4 elements are mandatory:

1.  The conda environment (see above for installation)
2.  The Sample Data Sheet
3.  The configuration file
4.  The input reads in fastq.gz format (R1,R2,I1,I2). 

--> If working with libraries that were already demultiplexed, please read section ["Working with already demultiplexed libraries"](#Working-with-already-demultiplexed-libraries).

## The samples data sheet

The sample data-sheet (SDS) is a simple file provided as delimited ( ; ) or xlsx format that contains information about each sample to process in the run. An example is proposed in ``` ./test_dataset/sampleInfo.csv and``./test_dataset/sampleInfo.xlsx ``` : 

| sampleName | CellType | Genome | gRNA_name | gRNA_sequence | orientation | Cas | PAM_sequence | PAM_side | Cut_Offset | type | index1 | index2 | path_to_files |
|----|----|----|----|----|----|----|----|----|----|----|----|----|----|
| VEGFA_s1_K562_pos | K562 | GRCh38 | VEGFAs1 | GGGTGGGGGGAGTTTGCTCC | positive | Cas9 | NGG | 3 | -4 | guideseq | AGGCAGAA | CTAAGCCT | ./my_folder1/ |
| VEGFA_s1_K562_neg | K562 | GRCh38 | VEGFAs1 | GGGTGGGGGGAGTTTGCTCC | negative | Cas9 | NGG | 3 | -4 | guideseq | TCCTGAGC | CTAAGCCT | ./my_folder2/ |

Mandatory columns are :

-   **`sampleName`** : Sample name to use.
    -   Will be use to name output files and folders.
    -   Samples with the same `sampleName` will be merged before processing ([see section "Merging samples"](#Merging-samples))
    -   Samples name **must not include** '-' in their name as this symbol is used in the pipeline for a special purpose. Instead, use "\_" or any other separator of your choice.
-   **`Genome`**: Uses to define which reference genome to use for each sample.
    -   This **must** be one of the values present in config file **`genome`** key.
-   **`gRNA_name`** : name of the gRNA used.
-   **`gRNA_sequence`**: Sequence of the gRNA **without** the PAM sequence.
-   **`orientation`** : which PCR orientation was chosen ["positive", "negative", "mix" if they share the same indexes]
    -   (this info is only used for metadata purposes, both PCR orientations are automatically processes by the pipeline).
-   **`Cas`**: name of the Cas used
-   **`PAM_sequence`**: Sequence of the PAM
-   `PAM_side`: [5 or 3] indicating if the PAM is 5' or 3'
-   **`Cut_Offset`**: Distance from gRNA end where the cut occurs [default : -4]
-   **`type`**: Type of experiment ["guideseq", "iguideseq"] or other. This value will define which sequence to trim. Type of library in the SDS file **must match** one identical type in the configuration file.
-   **`index1`**: Sequence of index 1 for demultiplexing
-   **`index2`**: Sequence of index 2 for demultiplexing
-   `path_to_files` : If skipping demultiplexing, path to folder containing R1 and R2 reads.

Additional columns can be added for metadata annotation purpose.

SDS format is automatically validated using the `snakemake.utils - validate` function.

### Merging samples

In certain scenarios, it may be beneficial to merge different samples from a library during the reads processing stage. This can be particularly useful when dealing with Multiple Replicates or +/-PCR orientations.

To achieve this, you can use the same sample name for multiple rows in the Sample DataSheet (SDS). Samples that share the same name will be merged during the reads processing, provided they meet the following criteria:

1.  **`Reference Genome`**: The samples must use the same reference genome.

2.  **`gRNA`**: The samples must have the same gRNA, both in terms of sequence and name.

3.  **`Cas Protein`**: The samples must use the same Cas protein, with identical PAM (Protospacer Adjacent Motif) and Offset values.

4.  **`Protocole`**: The samples must use the same dsODN (Oligodeoxynucleotide), defined in the "type" [guidese, iguideseq, ...].

If any of the above conditions are not met, an error will be raised, and the pipeline will be stopped. This ensures that only compatible samples are merged, maintaining the integrity of the data processing workflow.

Using the test SDS above, if you want to merge both positive and negative libraries, give the same sample name to both rows. As they use the same genome, gRNA, Cas & method, they will be aggregated in a single library.

| sampleName | CellType | Genome | gRNA_name | gRNA_sequence | orientation | Cas | PAM_sequence | PAM_side | Cut_Offset | type | index1 | index2 |
|----|----|----|----|----|----|----|----|----|----|----|----|----|
| VEGFA_s1_K562 | K562 | GRCh38 | VEGFAs1 | GGGTGGGGGGAGTTTGCTCC | positive | Cas9 | NGG | 3 | -4 | guideseq | AGGCAGAA | CTAAGCCT |
| VEGFA_s1_K562 | K562 | GRCh38 | VEGFAs1 | GGGTGGGGGGAGTTTGCTCC | negative | Cas9 | NGG | 3 | -4 | guideseq | TCCTGAGC | CTAAGCCT |

--> UMI and reads counts will still be breakdown to each PCR orientation in the final result table.

### Working with already demultiplexed libraries

In configuration file, set :

``` yaml
skip_demultiplexing: "TRUE"
```

If working with already demultiplexed libraries, we still need to get UMIs in order to perform the quantification.

The following approach is used here:

-   For each sample :

    -   Check that R1 and R2 are present in the folder defined in the sample datasheet column `'path_to_files'.`Each sample may be in a different folder, or not.

        -   Also check if I2 is present (contains barcode2 and UMI sequences).

        -   I1 is not required as demultiplexing was already performed.

    -   Create a symlink from R1, R2 and I2 files (if present) to 00-demultiplexing/

        -   **Do not move your raw files to 00-demultiplexing/ !!**

        -   **This folder is deleted after processing.**

    -   If I2 is present, the pipeline will proceed normally as required files (symlinks) are present in the 00-demultiplexed/ folder.

    -   If I2 is missing, the pipeline creates it from R2 reads header using the conversion script located in `03-misc/extract_I2_from_header.py` and proceed normally.

For this last option, it means that **R2 reads must contains the indexes in their header**, as generated by NGS platforms during automatic demultiplexing :

Example R2 reads :

``` yaml
@M02111:194:000000000-LT722:1:1101:16107:1339 2:N:0:TCCTGAGC+CTAAGCCTAATTCAGC
TTGAGTTGTCATATGTTAATAACGGTATAGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGTGCTGAATTAGGCTTAGG
+
>ABBCFFFFFFFGGGGGFGGGGHGGGHGHHGHGHGGGGHHHGGGGEEGHHHGHGGHHHGH5D5GAFGHGHGGHBGBFF
...
...
(continued)
```

The missing I2 files will be reconstructed from the R2 files, replacing the reads sequence by the index sequence present in the header (between "+" and end of line). Quality track is composed of "I" only :

Generated I2 reads:

``` yaml
@M02111:194:000000000-LT722:1:1101:16107:1339 2:N:0:TCCTGAGC+CTAAGCCTAATTCAGC
CTAAGCCTAATTCAGC
+
IIIIIIIIIIIIIIII
...
...
(continued)
```

## Prepare the configuration file

The configuration file is a yaml formatted file with key-value dictionary used to fine-tune the pipeline behavior. Settings will apply to **all samples of the run**.

An example of configuration file is proposed in `./test_dataset/configuration.yml`

--> config file must be present in the working directory when starting the pipeline.

### Metadata

Author and affiliation will be printed on the final report.

``` yaml
author: "Guillaume CORRE, PhD"
affiliation: "Therapeutic Gene Editing - GENETHON, INSERM U951, Paris-Saclay University, Evry, France"
contact: "gcorre@genethon.fr"
version: 'V1.1'
```

### Remove intermediate files

Whether to remove all intermediate files after run completion.

``` yaml
clean_intermediates_files: 'TRUE'

skip_demultiplexing: "FALSE"
```

### Path to Sample Data Sheet and read files

SDS path is relative to current folder (from where the pipeline is started). Absolute path can be used.

If demultiplexing is skipped, R1, R2, I1 and I2 reads will not be used. Path to samples must be indicated in the sample datasheet column `'path_to_files'`.

``` yaml
## Library informations
sampleInfo_path: "sampleInfo.csv"

read_path: "."  # path to reads if not current folder
R1: "Undetermined_S0_L001_R1_001.fastq.gz"
R2: "Undetermined_S0_L001_R2_001.fastq.gz"
I1: "Undetermined_S0_L001_I1_001.fastq.gz"
I2: "Undetermined_S0_L001_I2_001.fastq.gz"
```

### Reference genome

Genome name is user-defined but must be referenced using the exact same name in the Sample Data Sheet.

'Index' corresponds to the prefix used when bowtie2 index was built ([Build index manually]).

``` yaml
## path to references
genome:
  GRCh37:
    fasta: "/PATH_TO_REFERENCE/GRCh37/Sequences/GRCh37.primary_assembly.genome.fa"
    index: "/PATH_TO_REFERENCE/GRCh37/Indexes/Bowtie2/GRCh37.primary_assembly.genome" 
    annotation: "/PATH_TO_REFERENCE/GRCh37/Annotations/gencode.v19.annotation.gtf.gz"
  GRCh38:
    fasta: "/PATH_TO_REFERENCE/GRCh38/Sequences/GRCh38.primary_assembly.genome.fa"
    index: "/PATH_TO_REFERENCE/GRch38/Indexes/Bowtie2/GRCh38.primary_assembly.genome" 
    annotation: "/PATH_TO_REFERENCE/GRCh38/Annotations/gencode.v46.annotation.gtf.gz"
    oncogene_list: "/PATH_TO_REFERENCE/GRCh38/Annotations/OncoList_OncoKB_GRCh38_2025-07-04.tsv"
  GRCm39:
    fasta: "/PATH_TO_REFERENCE/GRCm39/Sequences/GRCm39.primary_assembly.genome.fa"
    index: "/PATH_TO_REFERENCE/GRCm39/Indexes/Bowtie2/GRCm39.primary_assembly.genome" 
    annotation: "/PATH_TO_REFERENCE/GRCm39/Annotations/gencode.vM36.annotation.gtf.gz"
    oncogene_list: ""
```

### Reads filtering

After adaptor & ODN triming and before alignment to the reference genome, reads that are too short are discarded. This filter is applied if **any** of the mates size is below this threshold.

``` yaml
################################################
minLength: 25 ## Minimal read length after trimming, before alignment
################################################
```

### Alignment to reference genome

Define which aligner to use and the range of fragment size.

``` yaml
## Alignement 
################################################
aligner: "bowtie2"   ## Aligner to use (bowtie2 only for now)
minFragLength: 100         # Minimal fragment length after alignment
maxFragLength: 1500        # Maximal fragment length after alignment 
rescue_R2: "TRUE" # keep R2 from unaligned pairs or pairs with too short R1 reads and align them as single-end reads.
################################################
```

### Insertion sites calling

After alignment on the genome, R2 reads are collapsed to single insertion points and aggregated if they cluster in a distance smaller than `ISbinWindow` defined here. Filters can be applied to exclude UMI with few reads (`minReadsPerUMI`) or insertion sites with few UMIs (`minUMIPerIS`).

Here, you can also define if you want to tolerate bulges in the alignment between the gRNA and gDNA.

``` yaml
################################################
## Off targets calling
tolerate_bulges: "TRUE"           # whether to include gaps in the gRNA alignment (this will change the gap penalty during SW pairwise alignment)
max_edits_crRNA: 6                # filter clusters with less or equal than n edits in the crRNA sequence (edits = substitutions + INDELs)
ISbinWindow: 100                  # insertion sites closer than 'ISbinWindow' will be clustered together
minReadsPerUMI: 4                 # Min number of reads per UMIs (>=)
minUMIPerIS: 4                      # Min number of UMI per IS (>=)
slopSize: 50                      # window size (bp) around IS (both directions) to identify gRNA sequence (ie 50bp = -50bp to +50bp)
min_predicted_distance: 100       # distance between cut site and predicted cut site to consider as predicted
################################################
```

### UMI correction

Due to potential sequencing errors, additional UMIs may be detected and a correction step is required.

For each cluster of Off Targets, a similarity matrix between all UMIs detected is calculated and similar UMI collapsed together if the editing distance is smaller than `UMI_hamming_distance` . The Adjacency method described in UMI-tools (@Smith2017) is used by default (see <https://umi-tools.readthedocs.io/en/latest/the_methods.html> for details).

``` yaml
################################################
# post alignment
minMAPQ: 20                      # Min MAPQ score to keep alignments 
UMI_hamming_distance: 1         # min distance to cluster UMI using network-based deduplication, use [0] to keep raw UMIs
UMI_deduplication: "Adjacency"  # method to correct UMI (cluster or Adjacency)
UMI_pattern: "NNWNNWNN"  
UMI_filter: "TRUE"              # If TRUE, remove UMIs that do no match the expected pattern [FALSE or TRUE]
################################################
```

### Reporting

``` yaml
################################################
# reporting
max_clusters: 100                 # max number of cluster alignments to report
minUMI_alignments_figure: 1       # filter clusters with more than n UMI in the report alignment figure (set to 0 to keep all clusters -> can be slow)
################################################
```

### Prediction

``` yaml
# Prediction
################################################
SWoffFinder:
  path: "/opt/SWOffinder_1.0.1/" ## Path to SWoffinder on your server (downloaded from https://github.com/OrensteinLab/SWOffinder)
  maxE: 6                 # Max edits allowed (integer).
  maxM: 6                 # Max mismatches allowed without bulges (integer).
  maxMB: 6                # Max mismatches allowed with bulges (integer).
  maxB: 3                 # Max bulges allowed (integer).
  window_size: 100
################################################
```

### Reads adapter & ODN trimming sequences {#reads-adapter-odn-trimming-sequences}

Indicate which sequence will be trimmed from R1 & R2 reads ends depending on the PCR orientation and ODN used.

``` yaml
################################################
# Sequences for the trimming steps

guideseq:
  positive:
    R1_trailing: "GTTTAATTGAGTTGTCATATGT"
    R2_leading: "ACATATGACAACTCAATTAAAC"
    R2_trailing: "AGATCGGAAGAGCGTCGTGT"
  negative:
    R1_trailing: "ATACCGTTATTAACATATGACAACTCAA"
    R2_leading: "TTGAGTTGTCATATGTTAATAACGGTAT"
    R2_trailing: "AGATCGGAAGAGCGTCGTGT"



iguideseq:
  positive:
    R2_leading: "ACATATGACAACTCAATTAAACGCGAGC"
    R2_trailing: "AGATCGGAAGAGCGTCGTGT"
    R1_trailing: "GCTCGCGTTTAATTGAGTTGTCATATGT"
  negative:
    R1_trailing: "TCGCGTATACCGTTATTAACATATGACAACTCAA"
    R2_leading: "TTGAGTTGTCATATGTTAATAACGGTATACGCGA"
    R2_trailing: "AGATCGGAAGAGCGTCGTGT"
    
    
    
olitagseq:
  positive:
    R1_trailing: "GGGGTTTAATTGAGTTGTCATATGTT"
    R2_leading: "AACATATGACAACTCAATTAAACCCC"
    R2_trailing: "TCCGCTCCCTCG"
  negative:
    R1_trailing: "CCCATACCGTTATTAACATATGAC"
    R2_leading: "GTCATATGTTAATAACGGTATGGG"
    R2_trailing: "TCCGCTCCCTCG"

tagseq:
  positive:
    R1_trailing: "TGCGATAACACGCATTTCGCATAA"
    R2_leading: "CTTATGCGAAATGCGTGTTATCGCA"
    R2_trailing: "AGATCGGAAGAGCGTCGTGT"
  negative:
    R1_trailing: "ATCTCTGAGCCTTATGCGAAATGC"
    R2_leading: "CGCATTTCGCATAAGGCTCAGAGAT"
    R2_trailing: "AGATCGGAAGAGCGTCGTGT"
    
################################################
```