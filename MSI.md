MSI module runs the MSI pipeline which clusters and classify sequences. Clustering is performed with cd-hit and sequence alignment is done using BLAST against a database that has to be provided. The pipeline is divided in five steps as follows:

A. Preprocess

B. Polish

C. Cluster

D. Primer processing

E. Classification

This steps are mentioned in Optional inputs as to which they are referred to.

## Module interactions

### Main inputs
* Input fastq file

* [Metadata file](https://github.com/nunofonseca/msi/blob/master/tests/metadata/metadata1.tsv). click to see example. 

#### Optional inputs
* Blast refdb (fasta file). If not given, blast doesn't run. (E)

* Cluster minimum reads. (C)

* Cd-hit clsuter threshold. (C)

* Primer max error. (D)

* Reads lengths. (A)

* Minimum phred score. (A)

* Minimum mapped fraction of reads to be included in cluster. (C)

* Minimum aligned fraction of read to be included in cluster. (C)

### Output
* bin.tsv (can only be downloaded if running Blast)

* binres.tsv (can only be downloaded if running Blast)

* results.fasta

* results.tsv

* running.stats.tsv

## References
* MSI repository: https://github.com/nunofonseca/msi?tab=readme-ov-file