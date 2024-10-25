This is my github page where I will document the steps that I took to finish question one for the bioinformatics test 3.
The first step is to create my directory will I will do the work. I used the following commands after logging into ISAAC:
```
cd /lustre/isaac/proj/UTK0318/test3/analysis
mkdir cdawe
cd cdawe
```
Now I will make a directory for flye which is the first program that I will use. This will assemble the nanopore reads provided. I used the following command:
```
mkdir 1_flye
cd 1_flye
```
Now that I am in the correct directory, I can begin to work on the test. I first need to symbolically link my rawdata files that were provided so that I can use them in my scripts. I used the following command:
```
ln -s ../../../raw_data/citrus/microcitrus_australasica_nanopore.4.fastq
```
Now I can donwload flye and create a new conda environment at the same time using the following command: 
```
conda create -n flye bioconda::flye
conda activate flye
```
```
nano flye.sh
```
```
#!/bin/bash
#SBATCH -J flye
#SBATCH -N 1
#SBATCH -c 48
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 3:00:00
#SBATCH --mem=250G
#SBATCH --mail-type=START,END,FAIL
#SBATCH --mail-user=cdawe@vols.utk.edu
#SBATCH -o "stdout.%j.%N"     # standard output
#SBATCH -e "stderr.%j.%N"     # optional, prints our standard error
flye --nano-raw microcitrus_australasica_nanopore.4.fastq \
     -g 340m \
     -o /lustre/isaac/proj/UTK0318/test3/analysis/cdawe/1_flye \
     -t 48

```
An interesting note about this script is not using the command:
```
eval "$(conda shell.bash hook)"
conda activate flye
```
I use anaconda instead of miniforge and with my other scripts I use for my research I never need to use this command, and this is the same in this case. This is not needed if I am using anaconda and use conda and conda environments in the /nfs/home/cdawe/anaconda3 directory instead of /nfs/home/cdawe/miniforge3. I think this is why I switched to anaconda awhile ago. 

Now I can submit my script using the following command:
```
sbatch flye.sh
```
While this is running, I can find the number of reads in my sample using the following command:
```
grep -c "^@" microcitrus_australasica_nanopore.4.fastq
```
Now I will fill in the first part of my results on my answer sheet.
Now that I have my results back, I can use BBmap to get the stats of my assembly so I can fill out the answer sheet with the statistics of my assembly. I first need to activate my BBmap environment that I used for class. To do this I must deactivate anaconda, switch to miniforge and reactivate bbmap. I used the following commands:
```
conda deactivate
/nfs/home/cdawe/miniforge3/bin/activate
conda activate bbmap
```
Now I can run BBmap on my assembly.fasta file. I used the following command:
```
stats.sh in=assembly.fasta > assembly.fasta.stats
``