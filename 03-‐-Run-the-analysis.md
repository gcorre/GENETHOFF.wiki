# run the analysis

From inside your analysis folder, run the following command after adjusting for number of CPU (-j) :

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

## usefull addition snakemake arguments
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

# Analysis success & error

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
