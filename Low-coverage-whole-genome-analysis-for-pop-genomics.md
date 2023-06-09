
## Run fastqc on all files in dir, then multiqc to summarize

```bash

fastqc reads/*.fastq -t 20 -o fastqc_out

cd ../

multiqc fastqc_out

## Then, open the resulting report multiqc_report.html in a browser

```


## PolyG trimming via sliding window from 5'-3' ends, recommended by Lou et al. 2022

```bash

mkdir ../fastp_polyg

for f1 in *_trimmed_R1.fastq
	do
        f2=${f1%%_trimmed_R1.fastq}"_trimmed_R2.fastq"
        fastp -i $f1 -I $f2 -w 16 --trim_poly_g --trim_poly_x -l 25 -A --cut_right -o "../fastp_polyg/fastp-$f1" -O "../fastp_polyg/fastp-$f2"
	done

-i, -I input fastq
-o, -O output fastq
--trim_poly_g --trim_poly_x -- trim poly g and poly (a/c/t) tails
-A disable adapter trimming (already adapter-trimmed)
-l minimum read L = 25
--cut_right = sliding window for trimming

```

## Need to remove spaces in fasta headers

```bash

mkdir ../renamed

cd ../fastp_polyg

for f1 in *_trimmed_R1.fastq
	do
        f2=${f1%%_trimmed_R1.fastq}"_trimmed_R2.fastq"
        reformat.sh -in1=$f1 -in2=$f2 -out1=../renamed/renamed-$f1 -out2=../renamed/renamed-$f2 underscore
	done

## delete unneeded files

rm ../fastp_polyg/*.fastq

```


## Subsample 15M read pairs, to reduce variation in coverage depth among samples

```bash

## If needed, get an estimate of the number of reads for some samples, e.g.

echo $(cat fastp-2022-USA-MD-Cecil-1-2-S66_trimmed_R1.fastq | wc -l)/4|bc

mkdir ../subsampled

cd ../renamed

for f1 in *.fastq
	do
        seqtk sample -s123 $f1 15000000 > "../subsampled/sub-$f1"
	done

## -s123 sets an identical seed, so you get the corresponding read pairs from each file.

## remove dirs with intermediate files. Each one of these dirs takes up about 2-3 Tb of space!

rm -r fastp_polyg
rn -r renamed

## Count reads for all fastq files (using R1 of the pair)

echo $(cat *R1.fastq|wc -l)/4|bc

```

## Run ISSRseq_ReferenceBased pipeline

```bash

ls subsampled/*_R1.fastq > samples.txt

sed 's/_R1.fastq//g' > samples2.txt

nohup ISSRseq_ReferenceBased.sh -O 2023_May_10_JS_nuclear -I subsampled -S samples.txt -R /data/cbarrett/angsd_analyses/js_reads_assoc_test/JS_allchr23.fasta -T 32 -M 25 -H 0 -P /data/cbarrett/angsd_analyses/js_reads_assoc_test/primers.txt -X 50 &

## Now, use the output dir to run ISSRseq_CreateBAMs pipeline. Will need to change the 'XXXXXXX' part in -O to _2023_05_10_12_43 after the previous command is issued.

nohup ISSRseq_CreateBAMs -O 2023_May_10_JS_nuclear_2023_05_10_12_43 -T 32 &

## This might take a few WEEKS!!!

```

## Run ANGSD to filter and compute genotype likelihoods

```bash

nohup angsd -out angsd_out/new_genolike -nThreads 32 -setMinChunkSize 30000 -bam new_bamfilielist.txt -GL 2 -only_proper_pairs 1 -remove_bads 1 -minQ 20 -minMapQ 20 -minInd 132 -doGlf 2 -doMaf 2 -doMajorMinor 1 -SNP_pval 1e-6 -doIBS 1 -doCounts 1 -doCov 1 -makeMatrix 1 &

## Check coverage

samtools depth  *bamfile*  |  awk '{sum+=$3} END { print "Average = ",sum/NR}'

samtools depth  sub-renamed-fastp-1925-CHN-Anhui-B-S37_trimmed_sorted_RG_DM.bam  |  awk '{sum+=$3} END { print "Average = ",sum/NR}'

## Or use bamtocov

## install with conda

install -c conda-forge -c bioconda bamtocov

## run for three samples
average-coverage.py bams/{sub-renamed-fastp-1885-India-S42_trimmed_sorted_RG_DM.bam,sub-renamed-fastp-1910-SKorea-Jeju-S45_trimmed_sorted_RG_DM.bam,sub-renamed-fastp-1916-CHN-Guangdong-S1_trimmed_sorted_RG_DM.bam} -o bamcov_stats.txt -t 

## run for all samples

average-coverage.py bams/*.bam -o bamcov_stats.txt -t

```

## Downsample/LD-thin keeping every 100 SNPs

```bash

zcat genolike.beagle.gz | awk 'NR % 1000 == 0' | cut -f 4- | pigz > new_subsampled.beagle.gz
zcat genolike.mafs.gz | cut -f 1,2 |  awk 'NR % 1000 == 0' | sed 's/:/_/g'| pigz > new_subsampled.pos.gz

```

## Estimate population structure for k = 1-8 with NGSAdmix

## For loop to run k=1-8 for 10 reps each

```bash

mkdir ../new_ngsadmix

for k in {1..15}; do
  for i in {1..5}; do
    NGSadmix -P 32 -likes new_subsampled.beagle.gz -K $k -minInd 175 -minMaf 0.05 -maxiter 10000 -o ../new_ngsadmix/output_k${k}_rep$i.txt
  done
done


## needed to re-run k=8 (interrupted, use SCREEN next time!)

  for i in {1..10}; do
    NGSadmix -P 32 -likes subsampled.beagle.gz -K 8 -minInd 132 -minMaf 0.05 -o output_k${k}_rep$i.txt
  done

## Get likelihoods
(for log in `ls *.log`; do grep -Po 'like=\K[^ ]+' $log; done) > new_logfile

## Next: try with a higher -minInd number (e.g. 230 or something)


for k in {1..8}; do
  for i in {1..10}; do
    NGSadmix -P 32 -likes subsampled.beagle.gz -K $k -minInd 237 -minMaf 0.05 -o output_k${k}_rep$i.txt
  done
done

```

## In R, format for CLUMPAK

```{r}

logs <- as.data.frame(read.table("new_logfile"))

logs$K <- c(rep("1", 10), rep("2", 10), rep("3", 10), rep("4", 10), rep("5", 10), rep("6", 10), rep("7", 10), rep("8", 10))

## if >10 K values, use:   logs$K <- c(rep("10", 5), rep("11", 5), rep("12", 5), rep("13", 5), rep("14", 5), rep("15", 5), rep("1", 5), rep("2", 
    5), rep("3", 5), rep("4", 5), rep("5", 5), rep("6", 5), 
    rep("7", 5), rep("8", 5), rep("9", 5))

write.table(logs[, c(2, 1)], "new_logfile_formatted", row.names = F, col.names = F, quote = F)

```

## Running clumpak

[ClumPak](http://clumpak.tau.ac.il/)

## Save a population file as such:

```bash

china
china
china
taiwan
taiwan
taiwan
taiwan
taiwan
taiwan
taiwan
taiwan
taiwan
taiwan
seus
seus
seus
seus
...

```

## Gather all ".qopt" files with ancestry proportions for all values of "K", and zip them into a .zip file (This is required, I use 7zip)

Or, 

```bash

zip admix.zip *.qopt

```

### Then choose "Distruct for mank Ks", Admixture, and uplad the .zip and pop files


## evalAdmix

/usr/local/src/evalAdmix/evalAdmix -beagle new_subsampled.beagle.gz -fname ../new_ngsadmix/output_k_rep8.txt.fopt.gz -qname ../new_ngsadmix/output_k_rep8.txt.qopt -o evaladmixOut.corres -P 30 -minMaf 0.05 -useSites 0.2 &


## MDS, rather crude exploratory analysis

```{r}

name <- "genolike.ibsMat"
m <- as.matrix(read.table(name))
mds <- cmdscale(as.dist(m))
plot(mds,lwd=2,ylab="Dist",xlab="Dist",main="multidimensional scaling")

```

## Run PCA on covariance matrix from ANGSD, and NGSAdmix output -- plot in R1

```{r}

### Save all sample names, populations/regions sampled, year, Q-values for K=1-8, and PCA eigenvectors in a .csv file

## load libraries 
library(ggplot2)
library(tidyverse)
library(tidyr)
library(dplyr)
library(ggsci)
library(ggpubr)

## Read in data

js8 <- read.csv("PCA_admix.csv",header=T)

## convert to "long" format
ngs2long <- js8 %>% gather(Ancestry, Proportion, q2x1:q2x2)
ngs3long <- js8 %>% gather(Ancestry, Proportion, q3x1:q3x3)
ngs4long <- js8 %>% gather(Ancestry, Proportion, q4x1:q4x4)
ngs5long <- js8 %>% gather(Ancestry, Proportion, q5x1:q5x5)
ngs6long <- js8 %>% gather(Ancestry, Proportion, q6x1:q6x6)
ngs7long <- js8 %>% gather(Ancestry, Proportion, q7x1:q7x7)
ngs8long <- js8 %>% gather(Ancestry, Proportion, q8x1:q8x8)

## Plotting ancestry by K

q2 <- ggplot(ngs2long, aes(fill=Ancestry, y=Proportion, x=reorder(ind, -Proportion))) + 
	  geom_bar(position="stack", stat="identity") +
      scale_fill_igv() +
      ggtitle("Ancestry for k = 2") +  facet_grid(~pop, scales= "free_x", space = "free_x")
	  
q3 <- ggplot(ngs3long, aes(fill=Ancestry, y=Proportion, x=reorder(ind, -Proportion))) + 
	  geom_bar(position="stack", stat="identity") +
      scale_fill_igv() +
      ggtitle("Ancestry for k = 3") +  facet_grid(~pop, scales= "free_x", space = "free_x")
	  
q4 <- ggplot(ngs4long, aes(fill=Ancestry, y=Proportion, x=reorder(ind, -Proportion))) + 
	  geom_bar(position="stack", stat="identity") +
      scale_fill_igv() +
      ggtitle("Ancestry for k = 4") +  facet_grid(~pop, scales= "free_x", space = "free_x")
	  
q5 <- ggplot(ngs5long, aes(fill=Ancestry, y=Proportion, x=reorder(ind, -Proportion))) + 
	  geom_bar(position="stack", stat="identity") +
      scale_fill_igv() +
      ggtitle("Ancestry for k = 5") +  facet_grid(~pop, scales= "free_x", space = "free_x")
	  
q6 <- ggplot(ngs6long, aes(fill=Ancestry, y=Proportion, x=reorder(ind, -Proportion))) + 
	  geom_bar(position="stack", stat="identity") +
      scale_fill_igv() +
      ggtitle("Ancestry for k = 6") +  facet_grid(~pop, scales= "free_x", space = "free_x")
	  
q7 <- ggplot(ngs7long, aes(fill=Ancestry, y=Proportion, x=reorder(ind, -Proportion))) + 
	  geom_bar(position="stack", stat="identity") +
      scale_fill_igv() +
      ggtitle("Ancestry for k = 7") +  facet_grid(~pop, scales= "free_x", space = "free_x")
	  
q8 <- ggplot(ngs8long, aes(fill=Ancestry, y=Proportion, x=reorder(ind, -Proportion))) + 
	  geom_bar(position="stack", stat="identity") +
      scale_fill_igv() +
      ggtitle("Ancestry for k = 8") +  facet_grid(~pop, scales= "free_x", space = "free_x")
	  
ggarrange(q2,q3,q4,q5,q6,q7,q8, nrow=7)

```


## PCAngsd

```bash

python3 /usr/local/src/pcangsd/pcangsd/pcangsd.py -b new_subsampled.beagle.gz -e 2 -t 32 -o output.pcangsd &

### This isn't working on myo, can't get pcangsd to install properly...

```


## However, I am able to run PCAngsd on Thorny Flat at WVU

```bash

#!/bin/bash
#SBATCH --partition=cfb0001
#SBATCH --job-nam=pcangsd_job
#SBATCH --nodes=1
#SBATCH --ntasks-per-node=20
#SBATCH --mem=40G

# Run pcangsd

pcangsd -b new_subsampled.beagle.gz -e 2 -t 20 -o output.pcangsd --tree --tree_samples samples.txt --selection --sites_save --pcadapt --admix --inbreedSamples --admix_alpha 50 --minMaf 0.05

```















