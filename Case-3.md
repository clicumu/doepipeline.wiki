# k-mer taxonomic classification of ONT MinION reads

## Data preperation
Download of data etc.

Download the MinION reads from SRA (publication: reference and parse the data using the nanopore_max_length.py script

#### Download data
```
wget <data source>
## If nessesary parse the data to replicate the test data using nanopore_max_length.py (SEED is set)
python nanopore_max_length.py CEPA-francisella-FSC200_20171107.fastq target.fastq 50000
python nanopore_max_length.py CEPA-francisella-FSC454_20180201.fastq near_neighbor.fastq 15000
```


<details><summary>nanopore_max_length.py</summary><p>

#### nanopore_max_length.py
```python 

    #!/usr/bin/env python3 -c
    import sys
    import random

    outputfile = open(sys.argv[2], "wt")
    readidfile = open(sys.argv[2].replace("fastq","readids"), "wt")

    if len(sys.argv) > 3:
        samplesize = int(sys.argv[3])
    else:
        samplesize = 50000
    ### PaRAMS
    SEED = 454
    random.seed(SEED)
    cut = 3000
    #samplesize = 50000

    nreads = 0
    with open(sys.argv[1],"rt") as f:
        for row in f:
            if row.startswith("@"):
                nreads += 1
    print("Number of reads in total: ", nreads)
    print("Sample size: ",samplesize)

    samples_selection = set(random.sample(range(nreads),samplesize))

    ## Count
    count = 0
    ncut = 0
    all = 0

    readids = []
    readDict = []

    with open(sys.argv[1], "rt") as f:
        while True:
            all += 1

            header = f.readline().strip()
            readids.append(header)
            if not header:
                break
            bases = f.readline().strip()
            length = len(bases)
            qh = f.readline().strip()
            qual = f.readline().strip()

            if len(bases) > cut:
                bases = bases[:cut]
                qual = qual[:cut]
                ncut +=1

            if len(set([all-1]) & samples_selection) > 0:
                count += 1
                readDict.append([header,bases,qh,qual,length])
            print(header.split(" ")[0], file=readidfile)

    readDict = sorted(readDict, key=lambda x:x[4],reverse=True)

    for header,bases,qh,qual,length in readDict:
        print(header,   file=outputfile)
        print(bases,    file=outputfile)
        print(qh,   file=outputfile)
        print(qual, file=outputfile)


    print(sys.argv[1])
    print("N selected,      {}".format(count))
    print("Reads trimmed    {}".format(ncut))

    outputfile.close()
    readidfile.close()
```

</p>
</details>


## Configuration
<details><summary>config.yaml</summary><p>

```yml
# Specify the design
design:
    type: ccf
    factors:
        # Each factor to vary is specified here.
        # Min/max: the smallest/largest values allowed
        # Low_init/high_init: the initial design space min and max. Is only used when not running the GSD screening step in the beginning.
        # Type: ordinal (integer), qualitative (categorical), quantitative (float)

        FILTER:
            min: 0
            max: 0.5
            low_init: 0.05
            high_init: 0.1
            type: quantitative
        PRECISION:
            min: 10
            max: 18
            low_init: 10
            high_init: 18
            type: ordinal
        MINHITS:
            min: 1
            max: 100
            low_init: 5
            high_init: 50
            type: ordinal
    responses:
        # Each response to measure is specified here
        # Criterion: minimize/maximize

        F1Score:
            criterion: maximize
            low_limit: 0.3
            target: 1

# All work and output files goes here
working_directory: "/home/davidsu/projects/2019/optimizeKraken/data/analysis/francisella_nano_grid_final"

# The name of the file containing the results (response values)
# The response in this file should be formatted like "RESPONSE,VALUE". One response per line.
results_file: "results.txt"

# Name the different pipeline steps to run
## krakendb_GTDB
pipeline:
    - KRAKEN
    - KRAKEN2
    - KRAKENFILTER
    - KRAKENFILTER2
    - CalculateResponse


KRAKEN:
    script: >
        conda activate krakenuniq;
        krakenuniq \
          --db /home/davidsu/projects/2019/optimizeKraken/databases/krakendb_GTDB/ \
          --threads 20 --fastq-input --hll-precision {% PRECISION %} --quick --min-hits {% MINHITS %} \
          --report-file kraken.report --output kraken.output \
         /home/davidsu/projects/2019/optimizeKraken/input_data/target.fastq;

    factors:
        PRECISION:
            substitute: true
        # KMERSIZE:
        #     substitute: true
        MINHITS:
            substitute: true

    SLURM:
        A: snic2017-7-75
        p: node
        n: 20
        t: 0-16:00:00
        C: mem256GB
        J: run_kraken_optkmers1
        o: slurm_KRAKENHLL1-Francisella.out
        e: slurm_KRAKENHLL1-Francisella.err


KRAKEN2:
    script: >
        conda activate krakenuniq;
        krakenuniq \
          --db /home/davidsu/projects/2019/optimizeKraken/databases/krakendb_GTDB/ \
          --threads 20 --fastq-input --hll-precision {% PRECISION %} --quick --min-hits {% MINHITS %} \
          --report-file kraken_near_neighbor.report --output kraken_near_neighbor.output \
          /home/davidsu/projects/2019/optimizeKraken/input_data/near_neighbor.fastq;

    # Specify the factors that are used in the script, and how to insert them in the script string
    # Here every factor is simply substituted
    factors:
        PRECISION:
            substitute: true
        # KMERSIZE:
        #     substitute: true
        MINHITS:
            substitute: true

    SLURM:
        A: snic2017-7-75
        p: node
        n: 20
        t: 0-16:00:00
        C: mem256GB
        J: run_kraken_optkmers2
        o: slurm_KRAKENHLL2-Francisella.out
        e: slurm_KRAKENHLL2-Francisella.err

KRAKENFILTER:
    script: >
        conda activate krakenuniq;
        krakenuniq-filter --db /home/davidsu/projects/2019/optimizeKraken/databases/krakendb_GTDB/ --threshold {% FILTER %} kraken.output > kraken-filtered.output;
        krakenuniq-report --db /home/davidsu/projects/2019/optimizeKraken/databases/krakendb_GTDB/ kraken-filtered.output > kraken.filtered.report

    # Specify the factors that are used in the script, and how to insert them in the script string
    # Here every factor is simply substituted
    factors:
        FILTER:
            substitute: true
        # KMERSIZE:
        #     substitute: true
    SLURM:
        SLURM:
        A: snic2017-7-75
        p: node
        n: 20
        t: 0-16:00:00
        C: mem256GB
        J: run_kraken_filter_optkmers1
        o: slurm_KRAKENHLL_filter1-Francisella.out
        e: slurm_KRAKENHLL_filter1-Francisella.err

KRAKENFILTER2:
    script: >
        conda activate krakenuniq;
        krakenuniq-filter --db /home/davidsu/projects/2019/optimizeKraken/databases/krakendb_GTDB/ --threshold {% FILTER %} kraken_near_neighbor.output > kraken-filtered_near_neighbor.output;
        krakenuniq-report --db /home/davidsu/projects/2019/optimizeKraken/databases/krakendb_GTDB/ kraken-filtered_near_neighbor.output > kraken_near_neighbor.filtered.report


    # Specify the factors that are used in the script, and how to insert them in the script string
    # Here every factor is simply substituted
    factors:
        FILTER:
            substitute: true
        # KMERSIZE:
        #     substitute: true
    SLURM:
        SLURM:
        A: snic2017-7-75
        p: node
        n: 20
        t: 0-16:00:00
        C: mem256GB
        J: run_kraken_filter_optkmers2
        o: slurm_KRAKENHLL_filter2-Francisella.out
        e: slurm_KRAKENHLL_filter2-Francisella.err


# Second and final pipeline step. The response is calculated
# No factors are used here and it's not run using SLURM
# Specify the output file with {% results_file %}
CalculateResponse:
    script: >
        python /home/davidsu/projects/2019/optimizeKraken/scripts/pipeline_parse_results.py --pipeline 358 -o {% results_file %} kraken.report kraken.filtered.report kraken_near_neighbor.report kraken_near_neighbor.filtered.report;
    #
    SLURM:
        A: snic2017-7-75
        p: core
        n: 1
        t: 0-0:01:00
        #C: mem128GB
        J: run_kraken_calculate_response
        o: slurm_KRAKENHLL-Francisella-CalculateResponse.out
        e: slurm_KRAKENHLL-Francisella.CalculateResponse.err

```
</p></details>

## Results

## Conclusions
