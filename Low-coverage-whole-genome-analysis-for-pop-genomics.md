
## Run ANGSD to filter and compute genotype likelihoods

```bash

nohup angsd -out angsd_out/new_genolike -nThreads 32 -setMinChunkSize 30000 -bam new_bamfilielist.txt -GL 2 -only_proper_pairs 1 -remove_bads 1 -minQ 20 -minMapQ 20 -minInd 132 -doGlf 2 -doMaf 2 -doMajorMinor 1 -SNP_pval 1e-6 -doIBS 1 -doCounts 1 -doCov 1 -makeMatrix 1 &

```

## Downsample/LD-thin keeping every 100 SNPs

```bash

zcat genolike.beagle.gz | awk 'NR % 100 == 0' | cut -f 4- | pigz > subsampled.beagle.gz
zcat genolike.mafs.gz | cut -f 1,2 |  awk 'NR % 100 == 0' | sed 's/:/_/g'| pigz > subsampled.pos.gz

```

## Estimate population structure for k = 1-8 with NGSAdmix

## For loop to run k=1-8 for 10 reps each

```bash

for k in {1..8}; do
  for i in {1..10}; do
    NGSadmix -P 32 -likes subsampled.beagle.gz -K $k -minInd 132 -minMaf 0.05 -o output_k${k}_rep$i.txt
  done
done


## needed to re-run k=8 (interrupted, use SCREEN next time!)

  for i in {1..10}; do
    NGSadmix -P 32 -likes subsampled.beagle.gz -K 8 -minInd 132 -minMaf 0.05 -o output_k${k}_rep$i.txt
  done

## Get likelihoods
(for log in `ls *.log`; do grep -Po 'like=\K[^ ]+' $log; done) > logfile

## Next: try with a higher -minInd number (e.g. 230 or something)


for k in {1..8}; do
  for i in {1..10}; do
    NGSadmix -P 32 -likes subsampled.beagle.gz -K $k -minInd 237 -minMaf 0.05 -o output_k${k}_rep$i.txt
  done
done

```

## In R, format for CLUMPAK

```{r}

logs <- as.data.frame(read.table("logfile"))

logs$K <- c(rep("1", 10), rep("2", 10), rep("3", 10), rep("4", 10), rep("5", 10), rep("6", 10), rep("7", 10), rep("8", 10))

write.table(logs[, c(2, 1)], "logfile_formatted", row.names = F, col.names = F, quote = F)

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

### Then choose "Distruct for many Ks", Admixture, and upload the .zip and pop files


## evalAdmix

/usr/local/src/evalAdmix -beagle subsampled.beagle.gz -fname ../ngsadmix_out/output_k_rep8.txt.fopt.gz -qname ../ngsadmix_out/output_k_rep8.txt.qopt -o evaladmixOut.corres -P 30 -minMaf 0.05 -useSites 0.2 &


## MDS

```{r}

name <- "genolike.ibsMat"
m <- as.matrix(read.table(name))
mds <- cmdscale(as.dist(m))
plot(mds,lwd=2,ylab="Dist",xlab="Dist",main="multidimensional scaling")

```

## Plotting ancestry coefficients as faceted, stacked bar graphs in R

```{r}

## Build a file in excel with individuals, populations, and all q-values (e.g. q1x1; q2x1, q2x2; q3x1, q3x2, q3x3 ...)

library(ggplot2)
library(tidyverse)
library(tidyr)
library(dplyr)
library(ggsci)
library(ggpubr)

## get long format for plotting
ngs2long <- js8 %>% gather(Ancestry, Proportion, q2x1:q2x2)
ngs3long <- js8 %>% gather(Ancestry, Proportion, q3x1:q3x3)
ngs4long <- js8 %>% gather(Ancestry, Proportion, q4x1:q4x4)
ngs5long <- js8 %>% gather(Ancestry, Proportion, q5x1:q5x5)
ngs6long <- js8 %>% gather(Ancestry, Proportion, q6x1:q6x6)
ngs7long <- js8 %>% gather(Ancestry, Proportion, q7x1:q7x7)
ngs8long <- js8 %>% gather(Ancestry, Proportion, q8x1:q8x8)

# make plots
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

# plot as a single figure  
ggarrange(q2,q3,q4,q5,q6,q7,q8, nrow=7)

##### need to figure out how to sort by q-value within each facet!!!!

```


## PCAngsd

```bash

python3 /usr/local/src/pcangsd/pcangsd/pcangsd.py -b subsampled.beagle.gz -e 2 -t 32 -o output.pcangsd &

### This isn't working, can't get pcangsd to install properly...

```