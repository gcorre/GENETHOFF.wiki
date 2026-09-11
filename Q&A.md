# How does GENETH'OFF differs from other pipelines ?

|Feature|GENETHOFF|GUIDE-seq v1.0.2/v2|iGUIDE-seq v1.2.0
|-:|:-:|:-:|:-:|
|Muti-species per run |Y | N | N
|Multiple PAM per run|Y|N|N
|Multiple ODN per run | Y|N|N
|Two PCR orientation per run| Y|Y|N
|Singleton/R2 rescue|Y|N|Y
|Multimapping support|Y|N|Y
|OT prediction|Y|N|N
|Oncogenes Annotation|Y|N|Y
|HTML report|Y|N|Y
|Merge samples|Y|N|Y
|Take INDELS (Bulges) into account|Y|Y|N
|Workflow manager|Y|N|Y
|Background correction | N|Y|N


# The workflow crashed when saving output file
Write permissions : In case of error, check that the user has read/write permission to the different reference/annotation files and working directory.  
Empty files : It may be the case that an empty file is generated during the processing, preventing the workflow to proceed to the end, despite internal file size control and bypasses.

# The pdf report cannot be generated
Latex : If PDF report generation failed, check whether tinytex is correctly installed in R.

# My libraries are already demultiplexed but the workflow failed:
Make sure the sample name and fastq files have the same prefix. For example, if sample name is "VEGFAs1", fastq files must be VEGFAs1_{R1/R2/I1/I2}.fastq.gz

# The workflow is excessively long:
library size should not be a problem. Instead, make sure the parameters for the prediction step are not too wide (many indels and mismatches tolerance). Also, reduce the number of sites to output in the report interactive table of gRNA:gDNA alignments. 

# configuration and sample data sheet unexpected format
Be sure to respect the separator in the CSV file or the YAML format. Both files are validated before the workflow starts. Make sure to enter accepted values when applicable.
