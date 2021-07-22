## <a name="System_requirement"></a> System requirement:
**System Memory Requirements:**  
- Due to requirements of some of this program's dependencies, it is highly recommended that METABOLIC-C is run on a system containing at least 100 Gb of memory.
- METABOLIC-G is not as demanding as METABOLIC-C and requires significantly less memory to run.

**System Storage Requirements:**

If you are planning to use only METABOLIC-G, you don't need to install GTDB-tk.

| Necessary Databases                   | Approximate System Storage Required |
| ------------------------------------- | ----------------------------------- |
| METABOLIC program with unzipped files | 7.69 Gb (including HMM database)    |
| GTDB-Tk Reference Data                | 28 Gb                               |
<br/>

[Go Back to the homepage](https://github.com/AnantharamanLab/METABOLIC/wiki)
<br/>
<br/>

## <a name="Dependencies_overview"></a> Dependencies overview:
**Programs required:**

1. **[Perl](https://www.perl.org) (>= v5.010)**
2. **[HMMER](http://hmmer.org/) (>= v3.1b2)**
3. **[Prodigal](https://github.com/hyattpd/Prodigal) (>= v2.6.3)**
4. **[Sambamba](https://github.com/biod/sambamba) (>= v0.7.0)** (only for METABOLIG-C)
5. **[BAMtools](http://github.org/pezmaster31/bamtools) (>= v2.4.0)** (only for METABOLIG-C)
6. **[CoverM](https://github.com/wwood/CoverM)** (only for METABOLIG-C)
7. **[R](https://www.r-project.org/) (>= 3.6.0, < 4.x)** # (some changes have been made in R 4.x, we suggest to use R 3.x)
8. **[Diamond](https://github.com/bbuchfink/diamond)**
9. **[Samtools](https://www.htslib.org)** (only for METABOLIG-C)
10. **[Bowtie 2](https://github.com/BenLangmead/bowtie2)** (only for METABOLIG-C)
11. **[GTDB-Tk](https://ecogenomics.github.io/GTDBTk/)** (only for METABOLIG-C)
12. **[gdown](https://github.com/wkentaro/gdown)** (for downloading METABOLIC_test_files.tgz)

Each of these programs should be in the PATH so that they can be accessed regardless of location. 

<br/>

**Perl and R Dependencies Detailed Instructions:**<br />
**Perl Modules:**<br />
&emsp;&emsp;To install, use the cpan shell by entering "perl -MCPAN -e shell cpan" and then entering<br />
&emsp;&emsp;"install [Module Name]", or install by using "cpan -i [Module Name]", or by entering<br />
&emsp;&emsp;"cpanm [Module Name]".<br />

```
Example 1:
perl -MCPAN -e shell cpan
install Data::Dumper

Example 2:
cpan -i Data::Dumper

Example 3:
cpanm Data::Dumper
```
&emsp;&emsp;&emsp;&emsp;1. *Data::Dumper*<br />
&emsp;&emsp;&emsp;&emsp;2. *POSIX*<br />
&emsp;&emsp;&emsp;&emsp;3. *Getopt::Long*<br />
&emsp;&emsp;&emsp;&emsp;4. *Statistics::Descriptive*<br />
&emsp;&emsp;&emsp;&emsp;5. *Array::Split*<br />
&emsp;&emsp;&emsp;&emsp;6. *Bio::SeqIO*<br />
&emsp;&emsp;&emsp;&emsp;7. *Bio::Perl*<br />
&emsp;&emsp;&emsp;&emsp;8. *Bio::Tools::CodonTable*<br />
&emsp;&emsp;&emsp;&emsp;9. *Carp*<br />
&emsp;&emsp;&emsp;&emsp;10. *File::Spec*<br />
&emsp;&emsp;&emsp;&emsp;11. *File::Basename*<br />
&emsp;&emsp;&emsp;&emsp;12. *Parallel::ForkManager*<br />
<br/>
**R Packages:**  
&emsp;&emsp;To install, open the R command line interface by entering "R" into the command line, and then enter<br />
&emsp;&emsp;"install.packages("[Package Name]")".<br />

```
Example:
R
install.packages("diagram")
q()
```

&emsp;&emsp;&emsp;&emsp;1. *diagram* **(v1.6.4)**<br />
&emsp;&emsp;&emsp;&emsp;2. *forcats* **(v0.5.0)**<br />
&emsp;&emsp;&emsp;&emsp;3. *digest* **(v0.6.25)**<br />
&emsp;&emsp;&emsp;&emsp;4. *htmltools* **(v0.4.0)**<br />
&emsp;&emsp;&emsp;&emsp;5. *rmarkdown* **(v2.1)**<br />
&emsp;&emsp;&emsp;&emsp;6. *reprex* **(v0.3.0)**<br />
&emsp;&emsp;&emsp;&emsp;7. *tidyverse* **(v1.3.0)**<br />
&emsp;&emsp;&emsp;&emsp;8. *ggthemes* **(v4.2.0)**<br />
&emsp;&emsp;&emsp;&emsp;9. *ggalluvial* **(v0.11.3)**<br />
&emsp;&emsp;&emsp;&emsp;10. *reshape2* **(v1.4.3)**<br />
&emsp;&emsp;&emsp;&emsp;11. *ggraph* **(v2.0.2)**<br />
&emsp;&emsp;&emsp;&emsp;12. *pdftools* **(v2.3)**<br />
&emsp;&emsp;&emsp;&emsp;13. *igraph* **(v1.2.5)**<br />
&emsp;&emsp;&emsp;&emsp;15. *tidygraph* **(v1.1.2)**<br />
&emsp;&emsp;&emsp;&emsp;16. *stringr* **(v1.4.0)**<br />
&emsp;&emsp;&emsp;&emsp;17. *plyr* **(v1.8.6)**<br />
&emsp;&emsp;&emsp;&emsp;18. *dplyr* **(v0.8.5)**<br />
&emsp;&emsp;&emsp;&emsp;19. *openxlsx* **(v4.1.4)**<br />

**To ensure efficient and successful installation of METABOLIC, make sure that all dependencies are properly installed prior to download of the METABOLIC software.** <br />
<br />
[Go Back to the homepage](https://github.com/AnantharamanLab/METABOLIC/wiki)
<br />
<br />


## <a name="Install_instructions"></a> Installation instructions:

1. Go to where you want the program to be and clone the github repository by using the following command:  
```
git clone https://github.com/AnantharamanLab/METABOLIC.git
```
&emsp;&emsp;or click the green button "download ZIP" folder at the top of the github and unzip the downloaded file.   
&emsp;&emsp;The perl and R scripts and dependent databases should be kept in the same directory.  

​		*NOTE: Before following the next step, make sure your working directory is the directory that was created by 				the METABOLIC download, that is, the directory containing the main scripts for METABOLIC (METABOLIC-				G.pl, METABOLIC-C.pl, etc.).*

***NOTE: We created a script for easily setting up dependent databases (step 2-8)***

We provide a "run_to_setup.sh" script along with the data downloaded from the GitHub for easy setup of dependent databases. This can be run by using the following command:  

```
bash run_to_setup.sh
```

Once you've run the bash script, it is not necessary to run Step 2-8 described below.



2. METABOLIC requires the KofamKOALA hmm and METABOLIC hmm databases   
   [KofamKOALA website](https://www.genome.jp/tools/kofamkoala/)

   2.1. Download KofamKOALA hmm database files: 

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

   &emsp;2.2. The METABOLIC hmm database in "METABOLIC_hmm_db.tgz" contains custom hmm files, self-parsed Pfam and TIRGfam files. It needs to be decompressed to the folder "METABOLIC_hmm_db" and stays in the same directory of KofamKOALA hmm database and scripts.  

```
  tar zxvf METABOLIC_hmm_db.tgz
```

3. METABOLIC uses the "METABOLIC_template_and_database" which contains the hmm result table and KEGG database information.  Decompress the METABOLIC_template_and_database.tgz to the folder "METABOLIC_template_and_database" and keep it in the same directory of KofamKOALA hmm database and scripts.  

```
  tar zxvf METABOLIC_template_and_database.tgz
```

4. This software also contains "Accessory_scripts.gz", which needs to be decompressed before use. 

```
  tar zxvf Accessory_scripts.tgz
```
5. This software also contains "Motif.tgz", which needs to be decompressed before use. 

```
  tar zxvf Motif.tgz
```
6. You will download the most recent dbCAN-fam-HMMs.txt into a directory (that is made by you) “dbCAN2”. And parse the dbCAN-HMMdb.txt by "batch_hmmpress_for_dbCAN2_HMMdb.pl".    

```
  mkdir dbCAN2
  cd dbCAN2
  wget http://bcb.unl.edu/dbCAN2/download/Databases/dbCAN-old@UGA/dbCAN-fam-HMMs.txt
  perl ../Accessory_scripts/batch_hmmpress_for_dbCAN2_HMMdb.pl
  cd ../
```
7. You will download the MEROPS Peptidase Protein Sequences (https://www.ebi.ac.uk/merops/download_list.shtml, No. 3 option). And parse the pepunit.lib by DIAMOND to make the BLASTP database.      

```
  mkdir MEROPS
  cd MEROPS
  wget ftp://ftp.ebi.ac.uk/pub/databases/merops/current_release/pepunit.lib
  perl ../Accessory_scripts/make_pepunit_db.pl
  cd ../
```
8. Finally, this software also contains "METABOLIC_test_files.tgz ", which needs to be decompressed before use. This is a set of test genomes and reads that you can use to test run the program to see if it works correctly before running your real samples. 

```
  tar zxvf METABOLIC_test_files.tgz
```
<br>

[Go Back to the homepage](https://github.com/AnantharamanLab/METABOLIC/wiki)
<br>
<br>

## <a name="Quick_installation"></a> Quick installation:

### Docker 

(Docker version METABOLIC is suggested by the authors when you have trouble in installing the standalone version METABOLIC)

(*Contributed by [Mr. Tin Ho](https://github.com/tin6150)*)

**1. Starting the Metabolic container via Docker:**

 Interactive run (note that content in container are ephemeral. saving kinda work if you use `docker commit ...`: 

```
cd METABOLIC; mkdir temp; tar xfz ~/Downloads/5_genomes_test.tgz
docker run -it -e DISPLAY=$DISPLAY -v /tmp/.X11-unix:/tmp/.X11-unix -v "$PWD":/tmp/home --user=$(id -u):$(id -g)  tin6150/metabolic
cd /opt/METABOLIC
perl METABOLIC-G.pl -help
perl /opt/METABOLIC/METABOLIC-G.pl -in-gn /tmp/home/5_genomes_test/Genome_files -o /tmp/home/metabolic_out
```

 Non interactive, scriptable run: 

```
docker pull tin6150/metabolic
docker run  -v "$(pwd)":/tmp/home --entrypoint "perl" tin6150/metabolic /opt/METABOLIC/METABOLIC-G.pl -t 34 -in-gn /tmp/home/5_genomes_test/Genome_files -o /tmp/home/metabolic_out
# Output will be in ./metabolic_out
```

**2. Debug runs/tests:**

```
docker run  -it -v $HOME:/home/tin tin6150/metabolic
docker exec -it pluto_amp bash                 # additional terminal into existing running container

# testing intermediary container use:
docker run  -it -v $HOME:/home/tin tin6150/base4metabolic
docker run  -it -v $HOME:/home/tin tin6150/perl4metabolic

# checking PERL5LIB @INC
env -i perl -V    # ignores the PERL5LIB env var
env    perl -V
# both should return the same output,
# but if root's env got inherited, clear it with something like export PERL5LIB=''
```

**3. Database for GTDB-Tk**

 GTDB-Tk is needed when running METABOLIC-C. You will need to first set up the GTDB-Tk database as:

```
GTDBTK_DATA_PATH=/tmp/GTDBTK_DATA
cd $GTDBTK_DATA_PATH
wget https://data.ace.uq.edu.au/public/gtdb/data/releases/release89/89.0/gtdbtk_r89_data.tar.gz
tar xzf gtdbtk_r89_data.tar.gz
# See https://github.com/Ecogenomics/GTDBTk for links to newer db

docker run  -v /tmp:/tmp --entrypoint "perl" tin6150/metabolic /opt/METABOLIC/METABOLIC-G.pl -t 34 -in-gn /tmp//5_genomes_test/Genome_files -o /tmp/metabolic_out
```
More information on Instructions of installing and building Docker version METABOLIC can be found here: https://github.com/AnantharamanLab/METABOLIC/tree/master/container
<br>
<br>
### Anaconda environment

(*Contributed by [Dr. Daan Speth](https://github.com/dspeth)*)

The coment below highlights the steps that worked to get an anaconda environment set up with all the dependencies required to run METABOLIC in both C and G mode (only dependent programs and Perl and R dependencies). Further down this thread I've posted a yaml file with the specifications for that environment.
<br>

**Note that this does not install METABOLIC itself but only the dependent environment. It still needs to clone METABOLIC from this repository, the resulting `METABOLIC` directory needs to be put in `$PATH` for the scripts to run. And all the dependent databases (steps 2-8 in Installation instructions) need to be set up too.**
<br>

**One additional step is required: the shebang line of the two main scripts (`METABOLIC-C.pl` and `METABOLIC-G.pl`) should be edited to match the perl installation in your conda environment (ie: `#! /path/to/conda/env/bin/perl`)**

\##############
Orginal comment:

I spent a bunch of time today getting METABOLIC installed in a conda environment, and I found that the order in which I installed the dependencies mattered for the success of the install. Finally got it working with the list of commands below.

the only actual issue is a dependency missing in the documentation:
Parallel::Forkmanager
edit: ah, and ggraph is listed as a dependency twice

Otherwise, I hope this is helpful for people trying to get the software installed

**conda channels I have added (r channel is not needed for the install):**

https://conda.anaconda.org/conda-forge/linux-64<br>
https://conda.anaconda.org/conda-forge/noarch<br>
https://conda.anaconda.org/bioconda/linux-64<br>
https://conda.anaconda.org/bioconda/noarch<br>
https://repo.anaconda.com/pkgs/main/linux-64<br>
https://repo.anaconda.com/pkgs/main/noarch<br>
https://repo.anaconda.com/pkgs/r/linux-64<br>
https://repo.anaconda.com/pkgs/r/noarch<br>

**create env**

conda create -n metabolic<br>
conda activate metabolic<br>

**conda install the required tools**

conda install sambamba<br>
conda install bamtools<br>
conda install coverm # installs perl 5.32<br>
conda install gtdbtk<br>
conda install diamond<br>
conda install bowtie2<br>
conda install R=3.6.0<br>

**conda install R dependencies**

conda install r-tidyverse=1.3.0<br>
conda install r-diagram<br>
conda install r-ggthemes<br>
conda install r-ggalluvial<br>
conda install r-ggraph<br>
conda install r-openxlsx<br>
conda install r-pdftools<br>

**conda install perl dependencies**

conda install perl-data-dumper # downgrades perl to 5.26.2<br>
conda install perl-excel-writer-xlsx<br>
conda install perl-posix<br>
conda install perl-getopt-long<br>
conda install perl-statistics-descriptive<br>
conda install perl-bioperl<br>

**get the one pesky perl dependency not available through conda**

conda install perl-app-cpanminus<br>
env PERL5LIB="" PERL_LOCAL_LIB_ROOT="" PERL_MM_OPT="" PERL_MB_OPT="" cpanm Array::Split<br>

**conda install gdown**

conda install gdown

**conda install the perl package to solve the first (and so far only) error**

conda install perl-parallel-forkmanager

(The original information could be found in [issue 27](https://github.com/AnantharamanLab/METABOLIC/issues/27))<br>

**Notice**: According to [Michal Strejcek](https://github.com/strejcem), conda has issues with Perl (Quoted here "Unfortunately, conda has issues with Perl. For example, installation of array::split previously exited with some compilation error. "); and if you are using R 4.x (we suggest to use R 3.x), some small changes need to be done in the script. Here is the link to his solutions to these issues: **https://github.com/AnantharamanLab/METABOLIC/issues/41**. 
<br>
<br>

**Run by Snakemake (additional)**<br>
(_Contributed by [Dr. Susheel Bhanu Busi](https://github.com/susheelbhanu) in [issue 27](https://github.com/AnantharamanLab/METABOLIC/issues/27#issuecomment-779603408)_)<br>
The yaml file for the environment setting up: https://github.com/AnantharamanLab/METABOLIC/files/5962517/metabolic_environment.txt (extension needs to be changed from ".txt" to ".yml ")<br>
<br>
METABOLIC can be run in a snakemake workflow as follows (as an example):
```
rule metabolic:
    input:
        fa="data/GL_R9_GL11_UP_2_O4.2.1.contigs.fasta",
        reads="data/metabolic_reads.txt"
    output:
        directory("metabolic_output")
    log:
        out="logs/metabolic.out.log",
        err="logs/metabolic.err.log"
    conda:
        os.path.join(ENV_DIR, "metabolic.yaml") # the same as metabolic_environment.yml
    params:
        gtdbtk=config["metabolic"]["db"],
        metabolic=config["metabolic"]["directory"]
    threads:
        config["metabolic"]["threads"]
    message:
        "Running metabolic for all ROCK bins"
    shell:
        "(date && "
        "export GTDBTK_DATA_PATH={params.gtdbtk} && "
        """env PERL5LIB="" PERL_LOCAL_LIB_ROOT="" PERL_MM_OPT="" PERL_MB_OPT="" cpanm Array::Split && """
        "perl {params.metabolic}/METABOLIC-C.pl -t {threads} -in-gn $(dirname {input.fa}) -r {input.reads} -o {output} && "
        "date) 2> {log.err} > {log.out}"
```
**Notice**: The Array::Split installation happens after the conda environment is built. Haven't found a way around this yet, but it seems to be working.

<br>

[Go Back to the homepage](https://github.com/AnantharamanLab/METABOLIC/wiki)