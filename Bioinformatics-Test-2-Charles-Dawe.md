Charles Dawe Test 2: 
 
The first step is to set up my directory in the /pickett_sphinx/teaching/EPP622_2024/test2/analysis/ directory. First I logged into sphinx, then I did the following command to get into the directory so I can make my cdawe directory: 
```bash
cd ../../../pickett_sphinx/teaching/EPP622_2024/test2/analysis/
```
Then I made my directory and cd into it. 
```bash
mkdir cdawe
cd cdawe
```
Now that I am in my directory, It is time to make a new directory and cd into it where I will run my fastqc commands. This command looks like this: 
```
mkdir 1_fastqc
cd 1_fastqc
```
I am making this directory and using fastqc so that I can evaluate the quality of my data before I begin trimming, read mapping, adding read groups and variant calling using various other programs. 
Now that I am in my 1_fastqc directory, I need to get ready to start running the program. The first step is getting the files into my 1_fastqc directory so that I can run the program on them. I will be using symbolic links to get them into the directory. The command looks like this:
```
for file in ../../../raw_data/SRR*
do
ln -s "$file" .
done
```
This successfully got the symbolic links of the SRR files into my 1_fastqc directory. The next step is loading fastqc so that I can run the program on our files in the 1_fastqc directory: The command looks like this: 
```
spack load fastqc
```
Now that I have fastqc loaded, I can run the program on all of the files using a for loop. The command looks like this:
```
for file in SRR*
do
fastqc "$file"
done
```
It is important that when these for loop commands are run, I am in my 1_fastqc directory. 
This successfully got me the SRR html file that I will use to look at our data more closely. But, to look at the file, I need to copy the html files to my own device so that I can inspect them. Before I run the command, I need to make sure that I am in a new terminal, which is located on my computer instead of in Sphinx. Once I am in my computers's terminal I can run the command. This command looks like this: 
```
scp "cdawe@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/cdawe/1_fastqc/*html" .
```
I had to make sure I used quotes, because it was giving an error for no matches found. This downloaded all 4 of the files onto my personal computer so that I can open them. Still on my local computer, I need to open each file and report the # of reads for each on my test answer sheet. The command to to this is:
```
open SRR*1*
```
Now that I have reported my # of reads for each of my non-trimmed datasets, I can go to the next step, which is using the program skewer which functions to trim the adapter sequences and low quality bases to improve the quality of my data. From my 1_fastqc directory, I now need to create a new directory which is where I will run my skewer program on my datasets. To do this I will run the following command: 
```
cd ..
mkdir 2_skewer
cd 2_skewer
```
Now that I am in my 2_skewer directory, I need to get the files into this directory so that I can run the skewer command. I will use a symbolic link command again and it will be exactly the same as the one I just used in the 1_fastqc directory. The command looks like this: 
```
for file in ../../../raw_data/SRR*
do
ln -s "$file" .
done
```
Now that I have symbolically linked my files into the 2_skewer directory, I can run my command on all 4. I will not have to load the skewer program like I did with fastqc because it is installed locally on sphinx already. The command looks like this: 
```
for file in SRR*
do
    BASE=$(basename "$file" | sed 's/.fastq//g')
    echo "$BASE"

    /sphinx_local/software/skewer/skewer \
    -t 2 -l 95 -Q 30 \
    -x AGATCGGAAGAGCGGTTCAGCAGGAATGCCGAGACCGATCTCGTATGCCGTCTTCTGCTTG \
    "$file" -o "$BASE"
done
```
I slightly changed the command from the lab, but it works the exact same way. I added quotation marks and changed the f to file to it would be consistent over all of my for loops. I got the same output as when we did this in class. 
Now that I have my trimmed fastq files, I can take a look at the quality change after trimming. To do this, I need to run fastqc again to get the fastqc files that can be used to check quality. The fastqc program should already be loaded from the previous run. I will use the exact same command but I now need to specify the loop to use the trimmed files instead of the original files. This is the command that will do that:
```
for file in SRR*trimmed.f*
do
fastqc "$file"
done
```
Now that I have my fastqc.html files in my directory. I can run the exact same scp command as before but I need to specify the 2_skewer directory instead. Again, I must be on my local computer for this to work. The command looks like this: 
```
scp "cdawe@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/cdawe/2_skewer/*html" .
```
Now I can open my files and take a peak at my trimmed datasets to see how much the quality changed. I need to report the # of reads again in my test answer sheet after opening. The command looks like this: 
```
open SRR*trimmed*html
```
Now that I have submitted my # of reads and verified that the datasets were indeed trimmed, I can move on to the next step, which is using the BWA program. (Burrows-Wheeler-Alignment) This is a program that will map reads to a reference genome. The first step is to move into a new directory. From my 2_skewer directory, I used the following command:
```
cd ..
mkdir 3_bwa
cd 3_bwa
```
Now I need to get the reference genome and my trimmed fastq files into my new directory. I also should make a new directory for my solenopsis genome. This command looks like this: 
```
mkdir solenopsis_genome_index
cd solenopsis_genome_index
```
The next step is to symbolically link the reference genome file into this new directory. I used the following command to do this: 
```
ln -s ../../../../../raw_data/genome/solenopsis_invicta_genome.fa.gz* .
```
The next step is to symbolically link all of the trimmed fast q files into the 3_bwa directory. 
```
cd ..
ln -s ../2_skewer/SRR*-trimmed.fastq . 
```
Now that we have the appropriate files needed for the bwa command, we need to load the bwa program and the samtools program so that we can map the reads to the reference genome. The command looks like this: 
```
spack load bwa
spack load samtools@1.15.1%gcc@8.4.1
```
Now that we have the modules loaded, we can run the for loop command to run all of the data files at once. To do this, I need to run the following command: 
```
for file in *fastq
do

basename=$(echo "$file" | sed 's/-trimmed.fastq//')

echo $basename

bwa mem -t 3 \
solenopsis_genome_index/solenopsis_invicta_genome.fa.gz \
$file \
| samtools sort -@ 10 -m 4G \
-o $basename.sorted.bam

done
```
Now that I have run bwa on all of files using the following for loop script, I can take a peak inside the files to find the primary and supplementary # of reads mapped. To do this, I need to use the command flagstat to give me the read map data about my datasets. I used the following command: 
```
for file in *bam 
do samtools flagstat $file > $file.stats 
done
```
This allows me to get the stats for each dataset so I can see the primary and supplementary # of reads mapped. I need to put this into my answer sheet and then I need to add read group information for my downstream analysis. This is accomplished with the program GATK. I need to make a for loop that can run all the datasets at once. I used the following command:
```
for file in SRR*_1.sorted.bam
do

basename=$(echo "$file" | sed 's/_1.sorted.bam$//')


/pickett_shared/software/gatk-4.2.6.1/gatk \
        AddOrReplaceReadGroups \
        --INPUT "$file" \
        --OUTPUT "${basename}_sorted.RG.bam" \
        --RGSM "$basename" \
        --RGLB "$basename" \
        --RGPL ILLUMINA \
        --RGPU "$basename"

done
```
This worked and gave me all the RG.bam files needed for the following programs I will need to run. Now I need to make the index files which will also be needed by the following programs. I will create a for loop for this as well with a similar structure. I had to re login because it is the following day so I need to reload samtools. I used this command:
```
spack load samtools@1.15.1%gcc@8.4.1
```
```
for file in  SRR*_sorted.RG.bam
do
samtools index "$file"
done
```
I now have all the files I need to continue on.
Now it is time to move on to the next step which is using Haplotype caller. The first step is to make a new directory. I used the following commands:
```
cd ..
mkdir 4_gatk
cd 4_gatk
```
Now I need to symbolically link the files needed for this step into my new directory. These files are the RG files, index files, and reference genome files. I used the following commands: 
``` 
ln -s $(readlink -e ../3_bwa/*ed.RG*) ./
ln -s $(readlink -e ../../../../raw_data/genome/solenopsis_invicta_genome.fa.gz) ./
ln -s $(readlink -e ../../../../raw_data/genome/solenopsis_invicta_genome.fa.gz.gzi) ./
ln -s $(readlink -e ../../../../raw_data/genome/solenopsis_invicta_genome.fa.gz.fai) ./
ln -s $(readlink -e ../../../../raw_data/genome/solenopsis_invicta_genome.dict) ./
```
Now that I have all the files I need to run the program, I will use a for loop to get all of the files done at once. I used the following command:
```
for file in SRR*_sorted.RG.bam
do

basename=$(echo "$file" | sed 's/_1.sorted.RG.bam$//')

  /pickett_shared/software/gatk-4.2.6.1/gatk \
        --java-options "-Xmx4G" \
        HaplotypeCaller \
        -R solenopsis_invicta_genome.fa.gz \
        -I "$file" \
        -O "${basename}_NC_052664.1.vcf" \
        -bamout "${basename}_sorted_NC_052664.1.RG.realigned.bam" \
        -L NC_052664.1
done
```
This successfully called variants on all 4 of my samples for a single chromosome. Now, for the answer sheet, I need to find the number of snps and indels for each dataset. This can be accomplished by using the program bfctools. First I must load the bfctools program using the following command:
```
spack load bcftools
```
Then I need to use bcftools to give me the number of SNPs and Indels. I will make a for loop that will make stats files for each of the datasets. The command looks like this:
```
for file in  SRR*NC*vcf
do
bcftools stats "$file" > "$file".stats.txt
done
```
Now I can peak into my stats files to get number of snps and indels and report it on my answer sheet. I used the following commands:
```
less SRR6922141_sorted.RG.bam_NC_052664.1.vcf.stats.txt
less SRR6922185_sorted.RG.bam_NC_052664.1.vcf.stats.txt
less SRR6922187_sorted.RG.bam_NC_052664.1.vcf.stats.txt
less SRR6922236_sorted.RG.bam_NC_052664.1.vcf.stats.txt
```
Next, I need to add a SNP example to my answer sheet. To do this, I can peak inside one of my vcf files to get one of the lines and use that line in IGV so I can see if the alignments in IGV support the variant. I used the following command: 
```
grep -v '^##' SRR6922141_sorted.RG.bam_NC_052664.1.vcf | head -n 3
```
Now that I have pasted my file and line that I want to examine into my answer sheet, I can look at it through IGV. The first step in using IGV is copying the files needed to my computer so that I can upload them into the IGV system. Again, I must be on my personal computer when running these commands. I used the following commands:
```
scp cdawe@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa .
scp cdawe@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.fai .
scp cdawe@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/cdawe/3_bwa/SRR6922141_sorted.RG.bam .
scp cdawe@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/cdawe/3_bwa/SRR6922141_sorted.RG.bam.bai .
scp cdawe@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/cdawe/4_gatk/SRR6922141_sorted.RG.bam_sorted_NC_052664.1.RG.realigned.bai .
scp cdawe@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/cdawe/4_gatk/SRR6922141_sorted.RG.bam_sorted_NC_052664.1.RG.realigned.bam .
scp cdawe@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/cdawe/4_gatk/SRR6922141_sorted.RG.bam_NC_052664.1.vcf .
```
Now that I have all of my files needed for IGV on my personal computer, I can begin to upload them into IGV. First I clicked the genome bar and uploaded the two genome files, then I clicked the tracks bar and uploaded the other 5 files needed. Next, I typed in NC_052664.1:16784 into the search bar so I could go to the specific location where the SNP is. Then I uploaded the picture to the answer sheet, and answered the question about whether the alignments supported the variant based on the information in the IVF screenshot. 
Next I need to find an indel in the same file and evaluate it using IVF as well. I will use a similar command to find a line that is an indel and evaluate that one. This is the command I used:
```
grep -v '^##' SRR6922141_sorted.RG.bam_NC_052664.1.vcf | head -n 30
```
I then scrolled down until I found an indel which was at position 836146 bp. I then did the same thing I did with the SNP to evaluate whether the alignment supported the variant. I typed in the file name and location into the search bar and posted the IGV screenshot of the indel's location. Then I answered the question about whether the alignments supported the variant. 
I am not completed with the normal part of the test. I can now move on to the extra credit part. The first step that I need to do for extra credit question 2 is to make a new directory for the GVCF programs. I used the following command: 
```
cd ..
mkdir 5_gatk_combine
```
Now we need to make a GVCF file for each of the datasets. I should do this in the 4_gatk directory similar to how we did this in class so the for loop will be easier to create. I will need to use a for loop for this command. I used the following command:
```
cd ../4_gatk
for file in SRR*_sorted.RG.bam
do

basename=$(echo "$file" | sed 's/_sorted.RG.bam$//')

  /pickett_shared/software/gatk-4.2.6.1/gatk \
        --java-options "-Xmx4G" \
        HaplotypeCaller \
        -R solenopsis_invicta_genome.fa.gz \
        -I "$file" \
        -O "${basename}.g.vcf" \
        -ERC GVCF
done
```
That command created the GVCF files for each and their accompanying index files. The files are located inside the 4_gatk directory. The next step that I need to do is combine all of the GVCF files together into one file so that I can call variants on all on the entire group of datasets. To do this, I must create symbolic links to the reference genome files as well as all of the GVCF files from class and the ones that I just created. I used the following commands:
```
cd ../5_gatk_combine
ln -s /pickett_sphinx/teaching/EPP622_2024/analyses/GVCFs/*.g.vcf .
ln -s $(readlink -e ../4_gatk/solenopsis_invicta_genome.*) .
ln -s $(readlink -e ../4_gatk/*.g.vcf) .
```
Now that I have all of my symbolic links ready, I can begin to run the command which will combine all of the GVCF files into one. I used the following commands:
```
ls *.g.vcf > sample.list
/pickett_shared/software/gatk-4.2.6.1/gatk \
	CombineGVCFs \
	-R solenopsis_invicta_genome.fa.gz \
	--variant sample.list \
	-O solenopsis_combined.g.vcf
```
Now that I have my combined GVCF file, I can can calculate the genotypes from the combined GVCF file using GenotypeGVCFs. I used the following command:
```
/pickett_shared/software/gatk-4.2.6.1/gatk \
	GenotypeGVCFs \
	-R solenopsis_invicta_genome.fa.gz  \
	-V solenopsis_combined.g.vcf \
	-O solenopsis_combined.vcf
```
I should now make a stats file so I can see the number of SNPs in the combined files. I used the following command:
```
spack load bcftools
bcftools stats solenopsis_combined.vcf > solenopsis_combined.vcf.stats.txt
less solenopsis_combined.vcf.stats.txt
```
Now I need to filter my combined vcf file to know which sites are likely to be real. I first made a new directory and then used the following command:
```
cd ..
mkdir 6_filter
cd 6_filter
```
Now I need to make symbolic links to the reference genome and to be combined vcf file. I used the following commands: 
```
ln -s $(readlink -e ../5_gatk_combine/solenopsis_invicta_genome*) .
ln -s $(readlink -e ../5_gatk_combine/solenopsis_combined.vcf*) .
```
I can now filter my combined vcfs with the following command:
```
/pickett_shared/software/gatk-4.2.6.1/gatk \
	VariantFiltration \
	-R solenopsis_invicta_genome.fa.gz  \
	-V solenopsis_combined.vcf \
	-O solenopsis_combined.GATKfilters.vcf \
	--filter-name "QD_filter" --filter-expression "QD < 2.0" \
	--filter-name "FS_filter" --filter-expression "FS > 60.0" \
	--filter-name "MQ_filter" --filter-expression "MQ < 40.0" \
	--filter-name "SOR_filter" --filter-expression "SOR > 4.0" \
	--filter-name "MQRankSum" --filter-expression "MQRankSum < -12.5" \
	--filter-name "ReadPosRankSum" --filter-expression "ReadPosRankSum < -8.0"
```
That is the last step. Now I can look at how many passing SNPs and Indels that I have. I used the following command to do this:
```
spack load bcftools
bcftools stats -f "PASS,." solenopsis_combined.GATKfilters.vcf > solenopsis_combined.GATKfilters.vcf.stats.txt
less solenopsis_combined.GATKfilters.vcf.stats.txt
```
After reporting the number of passing SNPs and Indels and checking to see that the number was lower than before due to filtering, I am now finished with the test. 