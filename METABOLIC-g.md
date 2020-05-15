<img src="https://github.com/AnantharamanLab/METABOLIC/blob/master/METABOLIC-G.jpg" width="30%">  

METABOLIC-G.pl is specifically for users who do not have metagenomic reads and only want to get metabolic profiles and biogeochemical cycling diagram of input genomes.

To run METABOLIC-G run the following command
```

perl your/path/to/put/METABOLIC-folder/METABOLIC-G.pl -in-gn [folder with all your genomes] -t [number of threads] -o [METABOLIC output folder] -m your/path/to/put/METABOLIC-folder

```

where:
* **your/path/to/put/METABOLIC-folder/METABOLIC-G.pl** is the path to the METABOLIC-G.pl script you downloaded
* **-in-gn** is the path to the folder with your genomes (ensure that they are in .fasta format, and are nucleotides)
If you are using amino acids as a start use:
* **-in** instead of -in-gn
* **t** is the number of threads (for example: -t 10)
* **-o** is the Metabolic output folder, which you can name however you want
* **-m** is the path to your general metabolic folder, which contains your scripts