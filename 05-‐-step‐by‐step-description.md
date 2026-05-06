# Demultiplexing

**Tool** : cutadapt

Undetermined fastq files are demultiplexed to `sampleName` fastq files according to barcodes present in the sample data sheet.

-   i1 and i2 fastq files are concatenated to a single fastq file (i3) according to the i2 file sequence order specified in the configuration file : 

|  i1 index | i2 index  | result i3 file  |
|---|---|---|
|BC1|BC2+UMI|BC1+BC2+UMI|
|BC1|UMI+BC2|UMI+BC2+BC1|

-   R1 and R2 fastq are demultiplexed according to i3 fastq files.  
--> **All libraries in a run must have the same i2 structure.**

# Merging samples
If multiples libraries share the same name in the sample datasheet, they will be merged. However, cutadapt prevent the demultiplexing of 2 barcodes to the same file.  
So the trick is that the 2 samples are first demultiplexed to fastq files with the same prefix and an index.  

For example, if one wants to merge 2 samples to "SAMPLEx_R{1,2}.fastq.gz", the pipeline will: 
- produce intermediate files with prefix "SAMPLEx" and index 1 and 2 (as there are 2 samples in this example)
  - SAMPLEx-1_R{1,2}.fastq.gz
  - SAMPLEx-2_R{1,2}.fastq.gz
- Merge files that share the same sample prefix


# UMI extraction

**Tool** : cutadapt
We here choose to keep using cutadapt instead of umi-tools for UMI extraction.

The UMI is extracted from the i3 fastq file generated before containing both i1 and i2 sequences in the order defined in the configuration file.  

* If the i3 structure was BC1+BC2+UMI, then UMI is extracted from 3' end of the sequence.
* If the i3 structure was UMI+BC2+BC1, then UMI is extracted from 5' end of the sequence.

The UMI pattern must be the same for all libraries in a run (this will be changed in the next update to accommodate unique pattern per library).  
The UMI must then be anchored to one end of the i3 read, be full size and the error rate can be adjusted in the configuration file.

The UMI sequence is then added to the read header :   
``` yaml
@M02111:194:000000000-LT722:1:1101:15707:1343_TTAGATTA 1:N:0:TCCTGAGC+CTAAGCCTTTAGATTA
```


# ODN and adaptors trimming:

**Tool** : cutadapt

The leading ODN sequence is remove from R2 reads according to the `method` defined in the sample data sheet for each sample.

Reads that **do not start** with the ODN sequence are discarded.

PCR orientation is automatically detected from ODN sequence and added to read name for future processing:

``` yaml
@M02111:194:000000000-LT722:1:1101:15707:1343_TTAGATTA_negative 1:N:0:TCCTGAGC+CTAAGCCTTTAGATTA
```
Illumina adaptors are also remove from the reads 3' end if present.


# Read filtering:

**Tool** : cutadapt

After trimming, only read pairs with **both** mates longer than a `minLength` defined in the configuration file are selected for alignment.

If the `rescue_R2` variable is set to `TRUE`, then R2 reads that are longer that `minLength` in a discarded pair are rescued and processed as single-end reads.

# Genome alignment:

**Tools**: Bowtie2

Reference sequences are specified in the configuration file. Index of the reference genome must be build before running the pipeline.

Trimmed reads pairs that passed the filtering steps are then aligned on the `reference genome` specified in the sample data sheet for each sample using the `aligner` specified in configuration file.

## Multi-hits management:

Multihits are reads with multiple possible equally good alignment positions in the genome. 

There are different strategies to account for those reads aligning to multiple possible positions : 

|Approach|Pro|Cons|
|---|---|---|
|Discard reads that map to different positions|No false-positive sites|True-positive site will be ignored|
|Assign read to all its positions|True-positive detected|False-positive sites<br/>Read count< alignments<br/>Needs an exhaustive detection of all putative positions|
|Assign weighted read abundance to all positions|True-positive detected</br>Read counts = Number of alignments|False-positive sites< alignments<br/>Needs an exhaustive detection of all putative positions|
|Assign read randomly to one position|True-positive detected<br/>Reduced computing time and resources<br/>Read counts = Number of alignments|False-positive sites<br/> true-positive abundance under-estimated|


We choose to keep only a single random alignment for each read instead of reporting all possible positions.

Multihit alignments with low MAPQ score are discarded except if the Alignment score (AS tag) is equal to the score of the second best alignment score (XS tag) .

On the long run, multi-hit reads will distribute randomly to all sites.

## Cutting site calling:

**Tool** : bedtools and awk

Following alignment on the reference genome, nuclease cutting sites are extracted from the start position of R2 read alignment.

Reads that align at the same cutting site with the same UMI are aggregated together keeping track of total reads count.

## UMI correction:

**Tool** : UMI-tools API (python script)

UMI sequences are corrected for potential sequencing error. UMI with less than n edits (hamming distance defined in the configuration file) are clustered together using [UMI-tools](https://umi-tools.readthedocs.io/en/latest/the_methods.html)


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