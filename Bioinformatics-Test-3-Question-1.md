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
For me this is not needed. I have never had to use this in my scripts that I do for my research and I do not know exactly why. I just make sure that I am in the conda environment needed for the command in the script and I get no errors.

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
source /nfs/home/cdawe/miniforge3/bin/activate
conda activate bbmap
```
Now I can run BBmap on my assembly.fasta file. I used the following command:
```
stats.sh in=assembly.fasta > assembly.fasta.stats
```
From looking at my stats file, I noticed that this is likely a much worse read set than what we used in class. For example, the N/L50 and N/L90 stats are in the KB, when they should be in the MB comparatively if the reads were high quality. Also, the main genome contig sequence was only 35 MB, when it should be over 300 MB comparatively. This caused me to want to do a fastqc script on the reads to see if I made a mistake or that these reads were truly this poor. I used the following commands to run fastqc on the raw data reads:
```
conda activate fastqc
```
```
nano fastqc.sh
```
```
#!/bin/bash
#SBATCH -J fastqc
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
fastqc -t 48 microcitrus_australasica_nanopore.4.fastq 
```
Now from my local computer, I securely copied the html file so I could visualize the fastqc. 
```
scp cdawe@dtn1.isaac.utk.edu:/lustre/isaac/proj/UTK0318/test3/analysis/cdawe/1_flye/microcitrus_australasica_nanopore.4_fastqc.html .
```
```
open microcitrus_australasica_nanopore.4_fastqc.html
```
This showed me that the reads are poor, and this explains why I have poor statistics for the flye results.
Now that I have checked that my results are correct, I can fill in the next part of the answer sheet with my stats that I got.
Now I can move on to the next step which is using compleasm which will improvemy genome assembly. I will start by switching to my compleasm conda environment:
```
conda activate compleasm
```
Now I will make a new directory for my compleasm work:
```
cd ..
mkdir 2_compleasm
cd 2_compleasm
```
I will now symbollically link my flye fasta file that I created in the last step.
```
ln -s ../1_flye/assembly.fasta
```
Now we can make a script and run compleasm. I used the following commands:
```
nano compleasm.sh
```
```
#!/bin/bash
#SBATCH -J compleasm
#SBATCH -N 1
#SBATCH -c 10
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 3:00:00
#SBATCH --mail-type=START,END,FAIL
#SBATCH --mail-user=cdawe@vols.utk.edu
#SBATCH -o "stdout.%j.%N"     # standard output
#SBATCH -e "stderr.%j.%N"     # optional, prints our standard error
compleasm download embryophyta
compleasm \
                run \
                -a assembly.fasta \
                -o assembly.compleasm \
                -t 10 \
                -l embryophyta
```
Now I can take a look at my compleasm files using the following command:
```
cd assembly.compleasm
cat summary.txt
```
Then I put my results into the answer sheet. Now I am finished with question 1.