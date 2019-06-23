# de-novo assembly of a bacterial genome

## Data preparation

The sequence data used for this case is available under BioProject accession [PRJNA16087] (SRA run accession [SRR518502]).

Download sequence data from the SRA using the [SRA-toolkit]:
```
fasterq-dump SRR518502
```

Subsample the read set to approximately 100X coverage using [seqtk]:
```
seqtk sample -s100 SRR518502_1.fastq 950000 > SRR518502_sample_1.fastq
seqtk sample -s100 SRR518502_2.fastq 950000 > SRR518502_sample_2.fastq
```

## Configuration

```
yaml file
```

## Results

## Conclusions

[PRJNA16087]: https://www.ncbi.nlm.nih.gov/bioproject/?term=PRJNA16087
[SRR518502]: https://trace.ncbi.nlm.nih.gov/Traces/sra/?run=SRR518502
[SRA-toolkit]: https://github.com/ncbi/sra-tools
[seqtk]: https://github.com/lh3/seqtk