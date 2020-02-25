### What can we learn from low coverage genome "skim sequencing"

Today in class you'll be analyzing some of the Oxford Nanopore data from the mini-maize genome we started sequencing. So far we've generated a little more than 9 gigabases of sequence data from Mini-maize, amounting to almost 4X coverage of the haploid genome size. 

![data](https://i.imgur.com/ueH7npk.png)

### Assembling a chloroplast genome

We'll start by taking 8,000 random reads, and trying to assemble a chloroplast together with wtdbg2, an ultra-fast genome assembly algorithm. https://github.com/ruanjue/wtdbg2

git clone https://github.com/ruanjue/wtdbg2

cd wtdbg2 && make

./wtdbg2 -i ../maize_subsample.fq -o maize_subsample -p 0 -k 15 -AS 2 -s 0.05 -L 5000

./wtpoa-cns -i maize_subsample.ctg.lay.gz -fo maize_subsample.ctg.fa

Next we'll look at the contigs, find the biggest one, which is probably the chloroplast. Let's blast it to the NCBI database. Can we build a distance-based tree of some of the alignments, and see which maize species and line our mini-maize is most closely related to?


### How repetitive is the corn genome?

18 years ago, Blake published this paper (https://genome.cshlp.org/content/11/10/1660.full.pdf+html) that assessed the repetitive content of the corn genome by randomly sequencing small pieces of around 10,000 Bacterial Artificial Clones (BACs). Today we're going to re-do this analysis and see if Blake was right!

I have uploaded our 8,000 random reads to the github link here (https://raw.githubusercontent.com/alexharkess/mini_maize_class/master/fastq_runid_15982e00f65887b19e6f3692f629d6dab2af2e09_0.fastq). Everyone individually grab a random chunk, copy and paste it into the NCBI blastx webserver (https://blast.ncbi.nlm.nih.gov/Blast.cgi?LINK_LOC=blasthome&PAGE_TYPE=BlastSearch&PROGRAM=blastx). 

Do this several times, and keep track of the annotations of each fragment you find. Is it a gene, a repetitive element (you'll see words like RT, reverse transcriptase, gag-pol, gypsy, copia, retrotransposon, repeat), or something else?

Now let's tally up the annotations, and estimate the repeat content of maize.  

