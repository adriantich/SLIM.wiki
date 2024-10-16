Edited by Adrià:

Here I will explain how I created ASHURE Module using existing Modules as templates. 

# Conceptual design
Before starting with the coding you need to conceptualize how the Module will look and how it will behave. The former should serve the latter and since this platform is not meant to be beautiful but useful, we need to focus on such porpoise. 

In this case ashure allows to use as a configuration file with all the specifications of the pipeline as input and by using it, ashure would know what to do. However, I do not wish the user to create this file, if that would be the case, then to run ashure from the command line it wouldn't be that trouble. I wanted to give the User the minimum user settable fields to make it simple. Thus I decided to have the following fields:

__Inputs:__

    Input fastq files

    Primers file

    Additional inputs, "Options":

    Reads length; Min cluster size; Threshold for clustering; Partitions to split seqs; Size of Sequence subsample; Iterations for clustering

__Outputs:__

    Consensus sequences

    Trimmed consensus

    Cluster center

# Installation
Once I have in mind what my module will do, I need to familiarise with the program and to know the dependencies required. In this case I concluded that as this is a full pipeline itself with many dependencies, a conda environment was the best option to use. 

For the Installation you will need to modify two files:

* [Get_dependencies.sh](https://github.com/adriantich/SLIM/blob/master/get_dependencies_slim_v0.6.2.sh): If the software can be downloaded or cloned from a repository you can add it here other than using devtools for instance for R packages. 

For the example I added:
```
# ASHURE
if [ ! -d "ASHURE" ]; then
	mkdir ASHURE
	cd ASHURE
	curl -OL https://github.com/BBaloglu/ASHURE/archive/refs/tags/v1.0.0.tar.gz
	tar -vxzf v1.0.0.tar.gz
	mv ASHURE-1.0.0/* .
	# download spoa
	curl -OL https://github.com/rvaser/spoa/archive/refs/tags/4.1.0.tar.gz
	tar -vxzf 4.1.0.tar.gz
	mv spoa-4.1.0 spoa
	cd ..
else
	echo "ASHURE is already there..."
fi
```


# Running part
I believe that the following part to code is the analysis itself. In this case, as mentioned you can use this configuration file to enter all the parameters. To create such file, preprocess the files and finally run the ASHURE I decided to create a bash script. You can also use R or python and even combine them. 
You have the 