MSI module runs the MSI pipeline which clusters and classify sequences. Sequence alignment is done using BLAST against a database that has to be provided. The pipeline is divided in five steps as follows:

A. Preprocess

B. Polish

C. Cluster

D. Primer processing

E. Classification

This steps are mentioned in Optional inputs as to which they are referred to.

## Module interactions

### Main inputs
* Input fastq file

* Metadata file

#### Optional inputs
* Blast refdb. (E)

* Cluster minimum reads

* Cdhit clsuter threshold

* Primer max error

* Reads lengths

* Minimum phred score

* Minimum mapped fraction of reads to be included in cluster

* Minimum aligned fraction of read to be included in cluster:

### Output

## References
* MSI repository: https://github.com/nunofonseca/msi?tab=readme-ov-file