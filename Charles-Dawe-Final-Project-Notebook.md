This the notebook where I will go over how I did my final project in bioinformatics. The first thing I need to do it log into ISAAC and get to my directory where I will do my work. I used the following commands in my terminal:
```
ssh cdawe@login.isaac.utk.edu
cd /lustre/isaac/proj/UTK0318/final_project/analysis/
mkdir cdawe
cd cdawe
```
Now that I have made my directory where I will start my work, I will make a new directory where I will work on the first part of the project which will be using hifiadapterfilt on my dataset to trim my raw data so that I can improve the quality so they can be used for my assembly. I used the following commands:
```
mkdir 1_hifiadapterfilt
cd 1_hifiadapterfilt
```
The next step is getting my raw data into the directory, I will use a symbolic link to save space in my directory. This data is located inside of a raw data file in my labs project directory. I used the following command: 
```
ln -s ../../../../../UTK0312/charles.dawe/Dlongi_SVG_HiFi/RawHiFiData/m84125_240217_061437_s4.hifi_reads.bc2005.bam
```
Now that I have my raw data file, which are PacBio reads of a DNA extraction sequence of a diachismimorpha longicaudata wasp, I can begin to trim them using HifiAdapterFilt. The first step is downloading the HifiAdapterFilt program. This program is not available through conda, so I will need to gitclone the github page to get the script and directories that are needed to run that program. I used the following commands:
```
git clone https://github.com/sheinasim/HiFiAdapterFilt.git
```
Now I have a HifiAdapterFilt directory which contains the files needed to run the HifiAdapterFilt.sh script that I will use in my slurm script. The flags used here are recommended to be used by the github page. The program automatically looks for bam files to use so there is no need for an input flag. I am basically running the hifiadapterfilt.sh script on my dataset. I do need to load hifiadapterfilts dependencies for this to work which are blast and bamtools. I used the following slurm script to run HifiAdapterFilt on my rawdata. 
```
nano dlongihifiadapterfilt.sh 
#!/bin/bash
#SBATCH --job-name="Dlongi_Hifi_adapterfilt"
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH -A ISAAC-UTK0318
#SBATCH -N 1
#SBATCH -c 20 
#SBATCH -t 3:00:00
#SBATCH --mail-user=cdawe@vols.utk.edu
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH -o "stdout.%j.%N"
#SBATCH -e "stderr.%j.%N"
module load bamtools/2.5.1
module load blast-plus/2.12.0
export PATH=$PATH:/lustre/isaac/proj/UTK0318/final_project/analysis/cdawe/1_hifiadapterfilt/HiFiAdapterFilt/DB
sh /lustre/isaac/proj/UTK0318/final_project/analysis/cdawe/1_hifiadapterfilt/HiFiAdapterFilt/hifiadapterfilt.sh \
	 -l 44 \
	 -m 97 \
	 -t 40 \
	 -o /lustre/isaac/proj/UTK0318/final_project/analysis/cdawe/1_hifiadapterfilt
```
I realized this after running the first time, but to get the blastout file to have content, you must put an export path command to tell the program where to find the blast DB directory. I figured this out from the standard error. 

Now that I am done with my HifiAdapterFilt, I want to check the quality difference that the program made. I will use fastqc to see the difference. 
First I need to check the quality of my input reads. They are in bam format so I must switch them over to fastq using samtools. I used the following script:
```
nano dlongirawdatafastqc.sh
#!/bin/bash
#SBATCH --job-name="rawdatafastqc"
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH -A ISAAC-UTK0318
#SBATCH -N 1
#SBATCH -c 4 
#SBATCH -t 3:00:00
#SBATCH --mail-user=cdawe@vols.utk.edu
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH -o "stdout.%j.%N"
#SBATCH -e "stderr.%j.%N"
module load samtools
module load fastqc
samtools fastq -@ 4 ../1_hifiadapterfilt/m84125_240217_061437_s4.hifi_reads.bc2005.bam | fastqc stdin 
```
Now I can work on running my next script which will be the fastqc on the trimmed file so that I can compare the two and see the difference. I used the following script:
```
nano dlongitrimmeddatafastqc.sh
#!/bin/bash
#SBATCH --job-name="trimmeddatafastqc"
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH -A ISAAC-UTK0318
#SBATCH -N 1
#SBATCH -c 4 
#SBATCH -t 3:00:00
#SBATCH --mail-user=cdawe@vols.utk.edu
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH -o "stdout.%j.%N"
#SBATCH -e "stderr.%j.%N"
module load fastqc
fastqc ../1_hifiadapterfilt/m84125_240217_061437_s4.hifi_reads.bc2005.filt.fastq.gz
```
I had to move this into the 2_fastqc directory because it ended up in the wrong directory using the following command:
```
cd ../1 hifiadapterfilt
mv m84125_240217_061437_s4.hifi_reads.bc2005.filt_fastqc.html ../2_fastqc/
```
I checked these results and everything looks fine and the data is high quality so I will move on now. 
Now that I have used HiFiAdapterFilt to trim my long read file and checked for quality using fastqc, I can start using hifiasm-meta to assemble my contigs from the reads. I will now make a new directory and download hifiasm-meta. I used the following commands:
```
cd ..
mkdir 3_hifiasm_meta
cd 3_hifiasm_meta
```
```
git clone https://github.com/xfengnefx/hifiasm-meta.git
cd hifiasm-meta && make
```
Now that I am in the right directory and have my program downloaded, I can make a script that will assemble my long reads into contigs. 
```
nano dlongihifiasmmeta.sh
#!/bin/bash
#SBATCH --job-name="Dlongi_Hifi_asmmeta"
#SBATCH --account=ISAAC-UTK0318
#SBATCH --partition=long-bigmem
#SBATCH --qos=long-bigmem
#SBATCH --mem=1900G
#SBATCH -N 1      
#SBATCH -c 48          
#SBATCH -t 144:00:00
#SBATCH --mail-user=cdawe@vols.utk.edu
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH -o "stdout.%j.%N"   
#SBATCH -e "stderr.%j.%N"
module load zlib/1.2.11-gcc
export PATH=$PATH:/lustre/isaac/proj/UTK0318/final_project/analysis/cdawe/3_hifiasm_meta/hifiasm-meta
hifiasm_meta -o SVG_HiFi_reads \
 -t 40 \
/lustre/isaac/proj/UTK0318/final_project/analysis/cdawe/1_hifiadapterfilt/m84125_240217_061437_s4.hifi_reads.bc2005.filt.fastq.gz
```
Notes about this script: I ran this on the short partition first to make sure it would work. This is because this script took a long time (>1day) and sat in a queue for a long time because the partition used (long-bigmem) usually has a long queue because all of the jobs running have memory over 1000G and probably will take longer than 1 day. I wanted to make sure that my script would run so I didn't have it fail after sitting in the queue for multiple days. The use of this partition was recommended by Ryan Kuster after multiple failed attempts previously with other partitions. The module zlib must be used with with hifiasm-meta because my input is a compressed file. The export PATH is used the same way as in hifiadapterfilt so that the program executable can be found by the ISAAC computers.

My script has now working and I can start my analysis of the contigs. The first step is to run a Diamond BLAST against a local database that I called FVall. This is a database with all of the known parasitoid wasp filamentous virus proteins. To do this I will first make a new directory where I will keep the database called 4_FVall. I used the following commands:
```
cd ..
mkdir 4_FVall
cd 4_FVall
```
Now I will download all of the proteins into this database from NCBI. To do this, I looked up all of the parasitoid filamentous viruses that are known (CcFV1, CcFV2, LbFV, EfFV, PoFV, PcFV, LhFV, and DmFV) in the ncbi search bar, and then I downloaded these proteins to my personal computer so that I can scp them into ISAAC.  I will explain one example. For CcFV2, I typed in the search bar cotesia congregata filamentous virus 2, and then clicked protein, send to, file, fasta, then I renamed the file using the following command:
```
mv sequence.fasta CcFV2.fasta
```
Once I had all of these downloaded, I scped them into the correct ISAAC directory using the following command from my personal computer:
```
scp CcFV1.fasta CcFV2.fasta DmFV.fasta EfFV.fasta LbFV.fasta LhFV.fasta PcFV.fasta PoFV.fasta cdawe@dtn2.isaac.utk.edu://lustre/isaac/proj/UTK0318/final_project/analysis/cdawe/4_FVall
```
I then concatenated them all into one file using the following command:
```
cat *fasta > AllFV.fasta
```
The next step is to download diamond onto my isaac and I will make a new directory for this. I used the following command:
```
cd ..
mkdir 5_diamond
cd 5_diamond
```
I then used conda to download diamond using the following command:
```
conda create -n diamond bioconda::diamond
conda activate diamond
```
I now need to make a diamond database out of the FVall database using the following command. (does not need to be in script, very fast)
```
cd ../4_FVall
diamond makedb \
--in AllFV.fasta \
--db AllFV_db \
--taxonmap /lustre/isaac/scratch/cdawe/NrDiamondDB/prot.accession2taxid \
--taxonnodes /lustre/isaac/scratch/cdawe/NrDiamondDB/nodes.dmp \
--taxonnames /lustre/isaac/scratch/cdawe/NrDiamondDB/names.dmp \
--threads 20
```
A note about this command is the use of the files for taxonomy. These are very useful for seeing the taxonomy information of hits in diamond. I downloaded these previously when working with the nr database from ncbi. 

Now that I have my diamond database, I can now run my script against the database using the hifiasm-meta gfa file as the query. But, first I need to change my gfa file to a fasta file using the program any2fasta. This also does not need to be in a script because it is very fasta. I need to download this program as well using conda. I used the following commands to switch the file over to fasta:
```
cd ../3_hifiasm-meta
conda create -n any2fasta bioconda::any2fasta
conda activate any2fasta
any2fasta SVG_HiFi_reads.p_ctg.gfa > SVG_HiFi_reads.p_ctg.fasta
```
Now I need to go back to the conda environment with diamond and my directory. I used the following commands:
```
conda activate diamond
cd ../5_diamond
```
Now I can make my script which will be used to confirm the existence of the filamentous virus. I used the following script called:
```
nano dlfvdiamondfvall.sh
#!/bin/bash
#SBATCH --job-name="dlfv_diamond_fvall"
#SBATCH --account=ISAAC-UTK0318
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH -N 1
#SBATCH -n 20
#SBATCH -t 3:00:00
#SBATCH --mail-user=cdawe@vols.utk.edu
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH -o "stdout.%j.%N"
#SBATCH -e "stderr.%j.%N"
diamond blastx -q ../3_hifiasm_meta/SVG_HiFi_reads.p_ctg.fasta \
-d ../4_FVall/AllFV_db.dmnd \
-o dlfvdiamondfvallresults.tsv \
--ultra-sensitive \
--header \
--outfmt 6 qseqid sseqid pident length mismatch gapopen qstart qend sstart send evalue bitscore staxids sscinames
```
The results of this script had hits with very high hits to a specific contig indicating that this contig was likely the filamentous virus. To get confirmation, I will check the size of the contig using the following awk commands found from chatGPT:
```
cd ../3_hifiasm_meta
awk '/^>/ {if (seqlen){print seqlen}; print $0; seqlen=0; next} {seqlen += length($0)} END {print seqlen}' SVG_HiFi_reads.p_ctg.fasta > SVG_HiFi_reads.p_ctg_sizes.fasta
awk '/^>/ {header=$0; next} $1 >= 130000 && $1 <= 140000 {print header; print $1}' SVG_HiFi_reads.p_ctg_sizes.fasta
```
This confirmed that the contig with the hits with high scores (>s197.ctg000223c
136790) was in fact the correct size of 130-140 kb indicating that it is the virus genome. 

Now I will move on the the final step which is annotating the genome using Prokka. I will make a new directory to do this called 6_prokka. I will now download prokka using conda. I used the following commands:
```
cd ..
mkdir 6_prokka
cd 6_prokka
conda create -n prokka bioconda::prokka
conda activate prokka
```
Before I can use prokka, I need to extract the contig out of the hifiasm-meta file. I used the following awk command to do this from ChatGPT: 
```
ln -s ../3_hifiasm_meta/SVG_HiFi_reads.p_ctg.fasta
awk '/^>s197\.ctg000223c/{flag=1; print; next} flag && /^>/{flag=0} flag' SVG_HiFi_reads.p_ctg.fasta > s197.ctg000223c.fasta
```
Now that prokka is downloaded, I can run the command to annotate the genome. A note here is that I do not need to use prokka in a script because it is extremely fast, and that I need to use the protein flag with the FVall database to annotate the genome with fv proteins. I used the following prokka command:
```
prokka --outdir dlongi_viral_contig_protein --prefix DlFV --kingdom Viruses --proteins ../4_FVall/AllFV.fasta --locustag DlFV --cpus 4 s197.ctg000223c.fasta
```
From looking at my results, I got hits to 20 of the 29 core genes found in all parasitoid filamentous viruses. This is a very good result.
For the final step of my project I want to do a diamond blastp using these proteins that were just found by prokka to confirm if there are any other core genes that were found by prokka but not identified. I made a new directory to do this inside of the prokka directory called diamond. I used the following commands:
```
mkdir diamond
cd diamond
conda activate diamond
```
I then used the following script called:
```
nano dlfvdiamondfvall2.sh
#!/bin/bash
#SBATCH --job-name="dlfv_diamond_fvall"
#SBATCH --account=ISAAC-UTK0318
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH -N 1
#SBATCH -n 20
#SBATCH -t 3:00:00
#SBATCH --mail-user=cdawe@vols.utk.edu
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH -o "stdout.%j.%N"
#SBATCH -e "stderr.%j.%N"
diamond blastp -q ../dlongi_viral_contig_protein/DlFV.faa \
-d ../../4_FVall/AllFV_db.dmnd \
-o dlfvdiamondfvallresults.tsv \
--ultra-sensitive \
--header \
--outfmt 6 qseqid sseqid stitle pident length mismatch gapopen qstart qend sstart send evalue bitscore staxids sscinames
```
These results gave me hits to 28/29 core genes, further confirming the result that this contig is indeed a novel filamentous virus genome from the parasitoid wasp species Diachismimorpha longicaudata. 
I want to note that if I had to submit this github for a paper, I would have switched all the language to third person, but I treated this as a notebook for my own sake. 

That concludes my final project. Thank you!



