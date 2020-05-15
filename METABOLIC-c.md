<img src="https://github.com/AnantharamanLab/METABOLIC/blob/master/METABOLIC-C.jpg" width="30%">  

METABOLIC-C.pl is specifically for users who have metagenomic reads and want to include them in the community analysis. 

`perl your/path/to/put/METABOLIC-folder/METABOLIC-C.pl -in-gn [folder with all your genomes] -t [number of threads] -o [METABOLIC output folder] -m your/path/to/put/METABOLIC-folder -r [omic reads parameter file]`

Where:
where:
* **your/path/to/put/METABOLIC-folder/METABOLIC-G.pl** is the path to the METABOLIC-C.pl script you downloaded
* **-in-gn** is the path to the folder with your genomes (ensure that they are in .fasta format, and are nucleotides)
If you are using amino acids as a start use:
* **-in** instead of -in-gn
* **t** is the number of threads (for example: -t 10)
* **-o** is the Metabolic output folder, which you can name however you want
* **-m** is the path to your general metabolic folder, which contains your scripts
* **-r** is the path to a text file containing information on where the paired fastq reads are (unzipped). See below for an example.

The [omic reads parameter file] is a text file with the extension .txt that contains the full path to the paired reads that you want to map to the genomes. Please notice that the paired reads path are on the same line and separated by a comma. Here is an example:

`#Reads pair name:
/slowdata/Reads/METABOLIC_test_reads/SRR3577362_sub_1.fastq,/slowdata/Reads/METABOLIC_test_reads/SRR3577362_sub_2.fastq
/slowdata/Reads/METABOLIC_test_reads/SRR3577362_sub2_1.fastq,/slowdata/Reads/METABOLIC_test_reads/SRR3577362_sub2_2.fastq`

