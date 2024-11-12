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
#SBATCH -N 1
#SBATCH -c 20 
#SBATCH -t 3:00:00
#SBATCH --mail-user=cdawe@vols.utk.edu
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH -o "stdout.%j.%N"
#SBATCH -e "stderr.%j.%N"
module load bamtools/2.5.1
module load blast-plus/2.12.0
export PATH=$PATH:/lustre/isaac/proj/UTK0318/final_project/analysis/cdawe/1_hifiadapterfilt/HiFiAdapterFilt
export PATH=$PATH:/lustre/isaac/proj/UTK0318/final_project/analysis/cdawe/1_hifiadapterfiltHiFiAdapterFilt/DB 
sh /lustre/isaac/proj/UTK0318/final_project/analysis/cdawe/1_hifiadapterfilt/HiFiAdapterFilt/hifiadapterfilt.sh \
	 -l 44 \
	 -m 97 \
	 -t 40 \
	 -o /lustre/isaac/proj/UTK0318/final_project/analysis/cdawe/1_hifiadapterfilt
```

