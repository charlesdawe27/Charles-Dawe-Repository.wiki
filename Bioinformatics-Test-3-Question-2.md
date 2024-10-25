This is my github page where I will document the steps that I took to finish question two for the bioinformatics test 3. I am starting out in the directory /lustre/isaac/proj/UTK0318/test3/analysis/cdawe in ISAAC. 
The very first thing that I want to do is prepare my answer sheet. I want to grab the number of DEL, DUP, INS, INV, TRA, and UNK from the vcf file that we created in class. I will do this by using the following commands from my /lustre/isaac/proj/UTK0318/test3/analysis/cdawe directory.
```
cd ../../../dogwood_genome/analysis/cdawe/3_cutesv/
```
```
cat CherBrave_Run1.gt.vcf.stats
```
This will show you the number for each stat but I had to add them up.
Now I can write this in my answer sheet so I can compare when I get my sniffles results. Now I can start the test after going back to the directory I was originally in using the following command:
```
cd -
```
For this question I need to redo the SV calling from the dogwood labs but use Sniffles this time, instead of CuteSV and record the differences. The first step is to make a new directory where I will redo the fastqc.
```
mkdir 3_fastqc
cd 3_fastqc
```
This part of the question will be exactly the same as the lab we did in class. I will start by activating my fastqc environment using the following command: 
From now on, I will only put the commands I used because it will be very similar as the lab. 
```
conda activate fastqc
```
```
ln -s /lustre/isaac/proj/UTK0318/dogwood_genome/raw_data/CherBrave_Run* .
```
```
ls *fastq.gz > files.txt
```
```
nano fastqc.sh
```
```
#!/bin/bash
#SBATCH -J fastqc
#SBATCH -N 1
#SBATCH -c 3
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 00:30:00
#SBATCH --array=1-3
#SBATCH --mail-type=START,END,FAIL
#SBATCH --mail-user=cdawe@vols.utk.edu
#SBATCH -o "stdout.%j.%N"     # standard output
#SBATCH -e "stderr.%j.%N"     # optional, prints our standard error
infile=$(sed -n -e "${SLURM_ARRAY_TASK_ID} p" files.txt)
fastqc -t 3 $infile
```
Note: I do not need to use the command:
eval "$(conda shell.bash hook)"
conda activate fastqc
when I am using conda. 
Moving to my personal computer:
```
scp cdawe@dtn1.isaac.utk.edu:/lustre/isaac/proj/UTK0318/test3/analysis/cdawe/3_fastqc/\*html
```
```
open *html
```
Now moving on to minimap:
```
cd ..
mkdir 4_minimap2
cd 4_minimap2
```
```
ln -s /lustre/isaac/proj/UTK0318/dogwood_genome/raw_data/AppSpring_1.0.0_Hap1.Chr11* .
ln -s /lustre/isaac/proj/UTK0318/dogwood_genome/raw_data/CherBrave_Run1_m64310e_211208_183918.fastq.gz
```
```
conda activate minimap2
```
Run read mapping:
```
nano minimap.sh
```
```
#!/bin/bash
#SBATCH -J minimap
#SBATCH -N 1
#SBATCH -c 48
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 3:00:00
#SBATCH --mail-type=START,END,FAIL
#SBATCH --mail-user=cdawe@vols.utk.edu
#SBATCH -o "stdout.%j.%N"     # standard output
#SBATCH -e "stderr.%j.%N"     # optional, prints our standard error
minimap2 -ax map-hifi -t 47 AppSpring_1.0.0_Hap1.Chr11.mmi CherBrave_Run1_m64310e_211208_183918.fastq.gz > CherBrave_Run1.sam
```
Convert sam to bam:
```
nano samtools.sh
#!/bin/bash
#SBATCH -J samtools
#SBATCH -N 1
#SBATCH -c 7
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 3:00:00
#SBATCH --mem=28G
#SBATCH --mail-type=START,END,FAIL
#SBATCH --mail-user=cdawe@vols.utk.edu
#SBATCH -o "stdout.%j.%N"     # standard output
#SBATCH -e "stderr.%j.%N"     # optional, prints our standard error
module load samtools
samtools sort -m 4G -@ 6 -o CherBrave_Run1.bam CherBrave_Run1.sam
samtools flagstat CherBrave_Run1.bam > CherBrave_Run1.stats
samtools index -@ 6 CherBrave_Run1.bam
```
```
rm CherBrave_Run1.sam
```
qualimap:
```
conda activate qualimap
nano qualimap.sh
#!/bin/bash
#SBATCH -J samtools
#SBATCH -N 1
#SBATCH -c 3
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 3:00:00
#SBATCH --mem=12G
#SBATCH --mail-type=START,END,FAIL
#SBATCH --mail-user=cdawe@vols.utk.edu
#SBATCH -o "stdout.%j.%N"     # standard output
#SBATCH -e "stderr.%j.%N"     # optional, prints our standard error
qualimap bamqc -bam CherBrave_Run1.bam -outdir bamstats -nt 3 --java-mem-size=10G
```
Now I am ready to work on the new part of the test. I need to install Sniffles and make a new directory. I used the following command:
```
cd ..
mkdir 5_sniffles
cd 5_sniffles
conda create -n sniffles bioconda::sniffles
conda activate sniffles
```
I need to symbolically link the files (bam,index,reference) needed for sniffles into my new directory. I used the following command.
```
ln -s ../4_minimap2/CherBrave_Run1.bam
ln -s ../4_minimap2/CherBrave_Run1.bam.bai
ln -s /lustre/isaac/proj/UTK0318/dogwood_genome/raw_data/AppSpring_1.0.0_Hap1.Chr11.fasta
```
Now I can create a script for my sniffles command. I used the following commands:
```
nano sniffles.sh
#!/bin/bash
#SBATCH -J sniffles
#SBATCH -N 1
#SBATCH -c 11
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 3:00:00
#SBATCH --mail-type=START,END,FAIL
#SBATCH --mail-user=cdawe@vols.utk.edu
#SBATCH -o "stdout.%j.%N"     # standard output
#SBATCH -e "stderr.%j.%N"     # optional, prints our standard error
sniffles \
--input CherBrave_Run1.bam \
--vcf CherBrave_Run1.gt.vcf \
--reference AppSpring_1.0.0_Hap1.Chr11.fasta \
--threads 10
```
I am not sure what flags to use here and I will ask about this in class and redo with the correct flags if need be. 
The next step is using survivor to get the stats of the vcf file. I did this to get the stats from the cuteSV from when I did this in class. I used the following commands:
```
conda activate survivor
SURVIVOR stats CherBrave_Run1.gt.vcf -1 -1 -1 CherBrave_Run1.gt.vcf.stats
cat CherBrave_Run1.gt.vcf.stats
```
Now I can fill out my answer sheet and compare the results. 