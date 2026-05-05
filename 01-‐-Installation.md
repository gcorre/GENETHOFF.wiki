
# Installation

In order to get a working environment, we recommend to clone the git repository :

``` bash
git clone https://github.com/gcorre/GENETHOFF
```

Your folder architecture should look similar to :

``` bash
GENETHOFF
├── 00-pipeline/
├── 01-envs/
├── 02-resources/
├── 03-misc/
├── test_dataset/
```

## Conda environments

Install the miniconda environment manager :

``` bash
## https://www.anaconda.com/docs/getting-started/miniconda/install

wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh

bash ~/Miniconda3-latest-Linux-x86_64.sh

source ~/.bashrc

conda update -n base -c conda-forge conda

conda install mamba -c conda-forge # faster packages manager, if libmamba not already in your conda distribution
```

Install the workflow manager snakemake in the base environment

``` bash
conda activate 
mamba install snakemake openpyxl # worflow manager 
```

Create the environment in your favorite path (-p) from the `environment.yaml` file:

``` bash
cd GENETHOFF/

mamba env create -f 01-envs/environment.yml
```

Install the latex dependencies for PDF report generation:

``` bash
# install tinytex dependencies
# If already installed but pdf report generation failed, reinstall setting force = TRUE
conda run -n GENETHOFF Rscript -e "tinytex::install_tinytex(force = FALSE)"
```

You should now have an environment named 'GENETHOFF' containing all the required programs when running:

``` bash
#list environments
mamba env list 

# programs version in GENETHOFF environment
mamba list -n GENETHOFF
```

## Reference genomes

The pipeline uses the bowtie2 program to align reads on the reference genome (@langmead2018).

For efficient genome alignment, you can use a pre-built index for Bowtie2. These indices can be downloaded from the [Bowtie2 website](https://bowtie-bio.sourceforge.net/bowtie2/index.shtml). Using a pre-built index saves computational resources and time, as it eliminates the need to build the index from scratch.

### Build index manually

If you decide to build the index, we recommend to **not** use haplotypes, scaffolds and unplaced chromosomes to avoid unnecessary multihits alignments. Instead, use the "primary Assembly" version from ensembl or gencode for example. Manually remove unwanted chromosomes if necessary using the seqkit program:

``` bash
conda activate GENETHOFF # load the 'GENETHOFF' environment to access tools

# keep only chromosomes, dicard scaffolds
seqkit grep  -r -p '^[chr]?[0-9XYM]+' Homo_sapiens.GRCh38.dna.primary_assembly.fa > your_clean_fasta
```

Then use the bowtie2 command line:

``` bash
bowtie2-build -@ {threads} {your_clean_fasta} {index_prefix}

conda activate           # return to "base" environment
```

The index prefix path will be used in the configuration file.

## Annotation

### Genes

Off-Target site annotation is performed from a GTF file that can be downloaded from any source (ensembl, gencode ...). The GTF file will be processed to keep only gene and exon features for annotation.

_**Both the GTF and fasta reference files should be downloaded from the same source for compatibility (especially in chromosome naming).**_

### Oncogenes

Off-targets sites can be annotated with an oncogene list if provided in the configuration file, otherwise, `NA` will be added.

We provide an example in the `02-ressources/` folder. This file is derived from the [oncoKB cancer gene list](https://www.oncokb.org/cancer-genes). A script is also available in `03-misc` to convert file downloaded from oncoKB website to compatible file format.

User can provide its own annotation file but it must contain the following columns separated by tabs:

-   Ensembl **transcript** ID (ie ENST00000318560, without version)

-   Onco_annotation (collapsed strings, ex : "oncogene \| TSG")

## Prediction tool

The pipeline uses the SWOffinder program (@yaish2024) to predict gRNA off-targets on the fly and annotate OT accordingly as predicted or not.

-   Install from the github repository : <https://github.com/OrensteinLab/SWOffinder>
-   Set the path to SWOffinder in the config file ([Prediction])