This module integrates the full ASHURE pipeline.
It runs the following steps:

1. Pseudo reference database generation

2. Concatamer identification

3. Consensus error correction

4. Primer identification

5. Cluster with OPTICS

## Module interactions

### Main inputs
* The fastq files to process. To be able to select multiple fastq at the same time, the shared pattern is needed. However, to have create such option, upload a tar.gz file with all the fasta files to process compressed in it.

* Primers file.

### Main outputs
* Consensus sequences.

* Trimmed Consensus sequences. This is the Consensus sequences without the primers.

* Cluster center sequences.
