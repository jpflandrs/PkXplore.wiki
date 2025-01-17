# Basic use

## Select a bank

Depending of your working schedule, you have to select the "bank" : a database of sequences extracted from RefSeq (Bacteria) or from RefSeq and Genbank (for Archaea).

The proteins are only containing Bacteria data (prefix is "ba"), the 16S, 23S and 5S contains both Bacteria and Archaea. 
TRECS is an acronym for Type+Representative[Reference]+Complete+Scaffold. The prefix "c" identifies a bank containing _also_ "candidatus" (or candidate) species, group on prokaryotes being at a given taxonomy level but currently uncultivated. Note that this identification may vary and this is why we construct a special Blast bank 

We select the sequences from their quality: 
* Reference or Representative are selected by the NCBI on the basis of the genome assembly quality and representativity
* Complete genome are expected to be of good quality as the assembly has been successful
* The confidence for Contig and Scaffold is lower
 
But also for their representativity
* Type strain is like a prototype of a species and is described during the initial publication of the species. It may not be well chosen and may not be at the center of the currently identified strains. In most of the cases T has a good value. Unfortunately the quality of the genomes may be low.
* Representative genomes are both taxonomically accurate and of the best quality available.

The 
## Select the number of recruited sequences

The first phase uses NCBI Blast. Blast detect similarities between the query and a database of sequences. Here we study only the nucleic sequence of a given protein or, more frequently the sequence of ribosomal RNA (as DNA, called rDNA).

Blast results are sorted by  “expect value” (E-values) that estimates how many matches would have occurred at a given score by chance. Here we can select from 30 to 100 sequences from the database that share "some" similarities with the query.

## 