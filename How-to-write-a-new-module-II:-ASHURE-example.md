Edited by Adrià:

Here I will explain how I created ASHURE Module using existing Modules as templates. 

# Conceptual design
Before starting with the coding you need to conceptualize how the Module will look and how it will behave. The former should serve the latter and since this platform is not meant to be beautiful but useful, we need to focus on such porpoise. 

In this case ashure allows to use as a configuration file with all the specifications of the pipeline as input and by using it, ashure would know what to do. However, I do not wish the user to create this file, if that would be the case, then to run ashure from the command line it wouldn't be that trouble. I wanted to give the User the minimum user settable fields to make it simple. Thus I decided to have the following fields:

    __Inputs:__

    Input fastq files

    Primers file

    *Additional inputs, "Options":*

    Reads length; Min cluster size; Threshold for clustering; Partitions to split seqs; Size of Sequence subsample; Iterations for clustering

    __Outputs:__

    Consensus sequences

    Trimmed consensus

    Cluster center