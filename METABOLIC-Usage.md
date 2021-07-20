### <a name="Metabolic_usage"></a> METABOLIC Usage:
<img src="https://github.com/AnantharamanLab/METABOLIC/blob/master/METABOLICWorkflow.jpg" width="90%"><br>
#### All Required and Optional Flags:

To view the options that METABOLIC-C.pl and METABOLIC-G.pl have, please type:

```
perl METABOLIC-G.pl -help
perl METABOLIC-C.pl -help
```

- **-in-gn [required if you are starting from nucleotide fasta files]** Defines the location of the FOLDER containing the genome nucleotide fasta files ending with ".fasta" to be run by this program
- **-in [required if you are starting from faa files]** Defines the location of the FOLDER containing the genome amino acid files ending with ".faa" to be run by this program
- **-r [required]** Defines the path to a text file containing the location of paried reads
- **-rt [optional]** Defines the option to use "metaG" or "metaT" to indicate whether you use the metagenomic reads or metatranscriptomic reads (default: 'metaG'). Only required when using METABOLIC-C
- **-t [optional]** Defines the number of threads to run the program with (Default: 20)
- **-m-cutoff [optional]** Defines the fraction of KEGG module steps present to designate a KEGG module as present (Default: 0.75)
- **-kofam-db [optional]** Defines the use of the full ("full") or reduced ("small") KOfam database by the program (Default: 'full'). "small" KOfam database only contains KOs present in KEGG module, using this setting will significantly reduce hmmsearch running time.
- **-p [optional]** Defines the prodigal method used to annotate ORFs ("meta" or "single")(Default: "meta")
- **-o [optional]** Defines the output directory to be created by the program (Default: current directory)

1. The directory specified by the "-in-gn" flag should contain nucleotide sequences for your genomes with the file extension ".fasta". If you are supplying amino acid sequences for each genome, these should be contained within a directory and have the file extension ".faa", and you will be using the "-in" option instead. Ensure that the fasta headers of each .fasta or .faa file is unique, and that your file names do not contains spaces (suggest to only use alphanumeric characters and underscores in the file names). If you want to use METABOLIC-C, only "fasta" files are allowed to perform the good analysis.
2. The "-r" flag allows input of a text file defining the path of metagenomic reads (if running METABOLIC-C). The metagenomic reads refer to the metagenomic read datasets that you used to generate the MAGs. Try to confirm that you are using unzipped fastq files instead of zipped files before you run METABOLIC-C. Sets of paired reads are entered in one line, separated by a ",". A sample for this text file is as follows:

```
#Read pairs: 
SRR3577362_sub_1.fastq,SRR3577362_sub_2.fastq
SRR3577362_sub2_1.fastq,SRR3577362_sub2_2.fastq
```

***Note that the two different sets of paired reads are separated by a line return (new line), and two 			reads in each line are separated by a "," but not " ," or " , " (no spaces before or after comma).***
<br>
<br>

#### Running Test Data:

The main METABOLIC directory also contains a set of 5 genomes and one set of paired metagenomic reads, which can be used to test whether METABOLIC-G and METABOLIC-C were installed correctly. These genomes and reads can be found within the directory `METABOLIC_test_files/`, which is contained within the METABOLIC program directory.

METABOLIC-C.pl and METABOLIC-G.pl can be run with the test data by using the `-test true` function of METABOLIC:

```
perl METABOLIC-G.pl -test true

perl METABOLIC-C.pl -test true
```
<br>
<br>

#### How To Run METABOLIC:

The main scripts that should be used to run the program are METABOLIC-G.pl or METABOLIC-C.pl.

In order to run METABOLIC-G starting from **nucleotide** sequences, **AT LEAST** the following flags should be used for METABOLIC-G:

```
perl METABOLIC-G.pl -in-gn [path_to_folder_with_genome_files] -o [output_directory_to_be_created]
```

  ***Note that you will use "-in-gn" to input your genome files (nucleotide sequences) containing folder***

In order to run METABOLIC-G starting from **amino acid** sequences, **AT LEAST** the following flags should be used for METABOLIC-G:

```
perl METABOLIC-G.pl -in [path_to_folder_with_genome_files] -o [output_directory_to_be_created]
```

  ***Note that you will use "-in" to input your genome files (amino acid sequences) containing folder***

In order to run METABOLIC-C, **AT LEAST** the following flags should be used for METABOLIC-C:

```
perl METABOLIC-C.pl -in-gn [path_to_folder_with_genome_files] -r [path_to_list_of_paired_reads] -o [output_directory_to_be_created]
```