### What can we learn from low coverage genome "skim sequencing"

Today in class you'll be analyzing some of the Oxford Nanopore data from the mini-maize genome we started sequencing. So far we've generated a little more than 9 gigabases of sequence data from Mini-maize, amounting to almost 4X coverage of the haploid genome size. 

![data](https://i.imgur.com/ueH7npk.png)

We'll start by taking 8,000 random reads, and trying to assemble a chloroplast together with wtdbg2, an ultra-fast genome assembly algorithm. https://github.com/ruanjue/wtdbg2

git clone https://github.com/ruanjue/wtdbg2

cd wtdbg2 && make


**How repetitive is the corn genome?**


