This is my github page where I will document the steps that I took to finish question two for the bioinformatics test 3. I am starting out in the directory /lustre/isaac/proj/UTK0318/test3/analysis/cdawe in ISAAC. 
The very first thing that I want to do is prepare my answer sheet. I want to grab the number of DEL, DUP, INS, INV, TRA, and UNK from the vcf file that we created in class. I will do this by using the following commands from my /lustre/isaac/proj/UTK0318/test3/analysis/cdawe directory.
```
cd ../../../dogwood_genome/analysis/cdawe/3_cutesv/
grep -c "DEL" CherBrave_Run1.gt.vcf
19915
grep -c "DUP" CherBrave_Run1.gt.vcf
391
grep -c "INS" CherBrave_Run1.gt.vcf
17678
grep -c "INV" CherBrave_Run1.gt.vcf
164
grep -c "TRA" CherBrave_Run1.gt.vcf
20464
grep -c "UNK" CherBrave_Run1.gt.vcf
0
```
Now I can write this in my answer sheet so I can compare when I get my sniffles results. Now I can start the test after going back to the directory I was originall in using the following command:
```
cd -
```
For this question I need to redo the SV calling from the dogwood labs but use Sniffles this time, instead of CuteSV and record the differences. The first step is to make a new directory where I will redo the fastqc.
```
mkdir 3_fastqc
cd 3_fastqc
```
This part of the question will be exactly the same as the lab we did in class. I will start by activating my fastqc environment using the following command: 
From now on, I will only put the commands I used because it will be the exact same as the lab. 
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

infile=$(sed -n -e "${SLURM_ARRAY_TASK_ID} p" files.txt)
fastqc -t 3 $infile