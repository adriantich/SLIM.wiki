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

* [Primers file](https://github.com/BBaloglu/ASHURE/blob/master/demo/primers.csv) (csv file). The expected structure of the primer csv must have the following columns:

    [fwd_id,fwd_seq,rev_id,rev_seq]

    fwd_id  = name of forward primer; 
    fwd_seq = sequence of forward primer; 
    rev_id = name of reverse primer; 
    rev_seq = sequence of reverse primer

### Main outputs
* Consensus sequences.

* Trimmed Consensus sequences. This is the Consensus sequences without the primers.

* Cluster center sequences.

## References

* ASHURE repository: https://github.com/BBaloglu/ASHURE
* ASHURE publication: https://besjournals.onlinelibrary.wiley.com/doi/10.1111/2041-210X.13561