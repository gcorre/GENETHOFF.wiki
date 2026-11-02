# How does GENETH'OFF differs from other pipelines ?

|Feature|GENETHOFF|GUIDE-seq v1.0.2/v2|iGUIDE-seq v1.2.0
|-:|:-:|:-:|:-:|
|Muti-species per run |X |  | 
|Multiple PAM per run|X||
|Multiple ODN per run |X||
|Two PCR orientation per run|X|X|
|Singleton/R2 rescue|X||X
|Multimapping support|X||X
|OT prediction|X||
|Oncogenes Annotation|X||X
|HTML report|X||X
|Merge samples|X||X
|Take INDELS (Bulges) into account|X|X|
|Workflow manager|X||X
|Background correction ||X|

# Troubleshooting
The workflow has been tested in multiple configurations but an unexpected error can still show up. Please submit an issue in that case and I will do my best to fix it quickly !


## The workflow crashed when saving output file
Write permissions : In case of error, check that the user has read/write permission to the different reference/annotation files and working directory.  
Empty files : It may be the case that an empty file is generated during the processing, preventing the workflow to proceed to the end, despite internal file size control and bypasses.

## The pdf report cannot be generated
Latex : If PDF report generation failed, check whether tinytex is correctly installed in R. Reinstall package using **force=T**

## My libraries are already demultiplexed but the workflow failed:
Make sure the sample name and fastq files have the same prefix. For example, if sample name is "VEGFAs1", fastq files must be VEGFAs1_{R1/R2/I1/I2}.fastq.gz

## The workflow is excessively long:
library size should not be a problem. Instead, make sure the parameters for the prediction step are not too wide (many indels and mismatches tolerance). Also, reduce the number of sites to output in the report interactive table of gRNA:gDNA alignments. 

## configuration and sample data sheet unexpected format
Be sure to respect the separator in the CSV file or the YAML format. Both files are validated before the workflow starts. Make sure to enter accepted values when applicable.

## Empty files 
The workflow should run quietly even if a library ends up being empty during the processing or if no OT sites are detected. If the problem persists, remove that library from the sample data sheet.

## Error during oncogene annotation

If you provide a custom annotation file for oncogenes, make sure it fits the expected format : a 2 column csv file with transcriptID in the first column and the annotation in the second column (oncogene/Tumor suppressging Gene for example) : 

"transcriptID";"Onco_annotation"  
"1";"ENST00000006015";"TSG"  
"2";"ENST00000009530";"Oncogene"  
...

## Incompatible chromosome naming scheme
The workflow will convert annotations and genome chromosome names to 'chr...'. If you use another database than ensembl, ucsc or gencode, make sure your chromosome names are the same.


