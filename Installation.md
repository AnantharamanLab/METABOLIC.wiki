## <a name="System_requirement"></a> System requirement:
**System Memory Requirements:**  
- Due to requirements of some of this program's dependencies, it is highly recommended that METABOLIC-C is run on a system containing at least 100 Gb of memory.
- METABOLIC-G is not as demanding as METABOLIC-C and requires significantly less memory to run.

**System Storage Requirements:**

If you are planning to use only METABOLIC-G, you don't need to install GTDB-tk.

|Necessary Databases|Approximate System Storage Required|
|---|---|
|METABOLIC program with unzipped files|7.69 Gb (including HMM database)|
|GTDB-Tk Reference Data|28 Gb|





1. Go to where you want the program to be and clone the github repository or click the green buttom "download ZIP" folder, and unzip. The perl and R scripts and dependent databases should be kept in the same directory.

```
    git clone https://github.com/AnantharamanLab/METABOLIC.git
```

2. METABOLIC requires the following programs to be added to your system path:  

    2.1. Perl (>= v5.010)  
      ```
      Perl modules:
      (to install, use: "perl -MCPAN -e shell cpan" or "cpan -i Data::Dumper"; to check if present, use "perldoc -l Data::Dumper")    
         use Data::Dumper;    
         use POSIX qw(strftime);    
         use Excel::Writer::XLSX;    
         use Getopt::Long;    
         use Statistics::Descriptive;  
         use Array::Split qw(split_by split_into);
         use Bio::SeqIO;
         use Bio::Perl;
         use Bio::Tools::CodonTable;
         use Carp;
     ```    
    2.2. [HMMER](http://hmmer.org/) (>= v3.1b2)   
    2.3. [Prodigal](https://github.com/hyattpd/Prodigal) (>= v2.6.3)        
    &emsp;Remarks: executable must be named prodigal and not prodigal.linux  
    2.4. [Sambamba](https://github.com/biod/sambamba) (>= v0.7.0)  
    2.5. [BAMtools](https://github.com/pezmaster31/bamtools/wiki) (>= v2.4.0)   
    2.6. [CoverM](https://github.com/wwood/CoverM)  
    2.7. [R](https://www.r-project.org/) (>= 3.6.0)  
        &emsp;Installing required R packages using Rscript:  
        &emsp;Copy and paste the following command into your terminal window (may require super user permissions to run):  
  
```
    Rscript -e 'install.packages("diagram", repos = "http://cran.us.r-project.org")'    
    Rscript -e 'install.packages("forcats", repos = "http://cran.us.r-project.org")'    
    Rscript -e 'install.packages("digest", repos = "http://cran.us.r-project.org")'    
    Rscript -e 'install.packages("htmltools", repos = "http://cran.us.r-project.org")'    
    Rscript -e 'install.packages("rmarkdown", repos = "http://cran.us.r-project.org")'    
    Rscript -e 'install.packages("reprex", repos = "http://cran.us.r-project.org")'    
    Rscript -e 'install.packages("tidyverse", repos = "http://cran.us.r-project.org")'    
    Rscript -e 'install.packages("stringi", repos = "http://cran.us.r-project.org")'    
    Rscript -e 'install.packages("ggthemes", repos = "http://cran.us.r-project.org")'    
    Rscript -e 'install.packages("ggalluvial", repos = "http://cran.us.r-project.org")'    
    Rscript -e 'install.packages("reshape2", repos = "http://cran.us.r-project.org")'    
    Rscript -e 'install.packages("ggraph", repos = "http://cran.us.r-project.org")'    
```    


   &emsp;&emsp;You can follow the install instructions of each program, or you could also    
   &emsp;&emsp;install them via Conda and add them to your system path:  
   &emsp;&emsp;Link: <https://anaconda.org>    
   
***NOTE: We created a script for easily setting up dependent databases (step 3-9)***

`bash run_set_up.sh`

Once you've run the bash script, it is not necessary to run Step 3-9 described below.
  
3. METABOLIC requires the KofamKOALA hmm and METABOLIC hmm databases   
  [KofamKOALA website](https://www.genome.jp/tools/kofamkoala/)
  
   3.1. Download KofamKOALA hmm database files: 

```
    mkdir kofam_database  
    cd kofam_database  
    wget -c ftp://ftp.genome.jp/pub/db/kofam/ko_list.gz  
    wget -c ftp://ftp.genome.jp/pub/db/kofam/profiles.tar.gz  
    gzip -d ko_list.gz  
    tar xzf profiles.tar.gz; rm profiles.tar.gz  
    mv ../All_Module_KO_ids.txt profiles  
    cd profiles  
    cp ../../Accessory_scripts/batch_hmmpress.pl ./  
    perl batch_hmmpress.pl  
```

   &emsp; &emsp;3.2. The METABOLIC hmm database in "METABOLIC_hmm_db.tgz" contains custom hmm files, self-parsed Pfam and TIRGfam files. It needs to be decompressed to the folder "METABOLIC_hmm_db" and stays in the same directory of KofamKOALA hmm database and scripts.  

```
  tar zxvf METABOLIC_hmm_db.tgz
```
  
4. METABOLIC uses the "METABOLIC_template_and_database" which contains the hmm result table and KEGG database information.  
Decompress the METABOLIC_template_and_database.tgz to the folder "METABOLIC_template_and_database" and keep it in the same directory of KofamKOALA hmm database and scripts.  
```
  tar zxvf METABOLIC_template_and_database.tgz
```

5. This software also contains "Accessory_scripts.gz", which needs to be decompressed before use. 
```
  tar zxvf Accessory_scripts.tgz
```
6. This software also contains "Motif.tgz", which needs to be decompressed before use. 
```
  tar zxvf Motif.tgz
```
7. You will download the most recent dbCAN-fam-HMMs.txt into a directory (that is made by you) “dbCAN2”. And parse the dbCAN-HMMdb.txt by "batch_hmmpress_for_dbCAN2_HMMdb.pl".    
```
  mkdir dbCAN2
  cd dbCAN2
  wget http://bcb.unl.edu/dbCAN2/download/Databases/dbCAN-old@UGA/dbCAN-fam-HMMs.txt
  perl ../Accessory_scripts/batch_hmmpress_for_dbCAN2_HMMdb.pl
  cd ../
```
8. You will download the MEROPS Peptidase Protein Sequences (https://www.ebi.ac.uk/merops/download_list.shtml, No. 3 option). And parse the pepunit.lib by DIAMOND to make the BLASTP database.      
```
  mkdir MEROPS
  cd MEROPS
  wget ftp://ftp.ebi.ac.uk/pub/databases/merops/current_release/pepunit.lib
  perl ../Accessory_scripts/make_pepunit_db.pl
  cd ../
```
9. Finally, this software also contains "5_genomes_test.tgz", which needs to be decompressed before use. This is a set of 5 genomes that you can use to test run the program to see if it works correctly before running your real samples. (see end of page)
```
  tar zxvf 5_genomes_test.tgz
```

