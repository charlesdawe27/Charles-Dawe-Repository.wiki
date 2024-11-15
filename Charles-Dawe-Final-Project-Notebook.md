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
Now that I am in the right directory and have my program downloaded, I can make a script that will assemble my long reads into a contig. 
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
Notes about this script: I ran this on the short partition first to make sure it would work. This is because this script took a long time (>1day) and sat in a queue for a long time because the partition used (long-bigmem) usually has a long queue because all of the jobs running have memory over 1000G and probably will take longer than 1 day. I wanted to make sure that my script would run so I didn't have it fail after sitting in the queue for multiple days. The use of this partition was recommended by Ryan Kuster after multiple failed attempts previously with other partitions. the module zlib must be used with with hifiasm-meta because my input is a compressed file. The export PATH is used the same way as in hifiadapterfilt so that the program executable can be found by the ISAAC computers.