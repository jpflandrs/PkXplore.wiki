# PkXplore

## The Prokaryotes Phylogenetics Explorer Workshop in short

This is a small explorer of the phylogeny of Bacteria and Archaea (aka Prokaryotes, Pk) based on the nucleic sequences of some rDNA genes (16S only in this demontration). 
You may play with [the WEBSITE](https://pkxplore.univ-lyon1.fr/nucworkshop). Have a look also to [MSGlimpse](https://github.com/jpflandrs/MSGlimpse/blob/main/README.md).
The whole project will include 23S and 5S rDNA and some frequently nucleic sequences databases of proteins like DNA-directed RNA polymerase β (rpoB) and Elongation Factor Tu (tuf) or groEL chaperonins.
A version devoted to protein will appear if I have some time left.
Note that the program is still in developpment even if it is fully functionnal.

## Projects

- A version devoted to protein sequences is planned, may be in the [riboDB](https://umr5558-proka.univ-lyon1.fr/riboDB/ribodb.cgi) context.
- [riboDB](https://umr5558-proka.univ-lyon1.fr/riboDB/ribodb.cgi) will be hosted here soon.

## Aim

The website is oriented toward teaching/learning the basic use of phylogeny

- To quickly and easily discover the various phases of a phylogenetic study
 - Then the same process can be done again with other methods by using the downloaded data
 - To discover the relations between Bacteria and Archaea species.

It is also a way to explain some aspect of the analysis of bacteria communities (metagenome analysis).
- In our team, on the research side
 - It is used to quickly select a putative taxonomy level when required in a given process (typically to document the PGAP yaml file). 
 - We use it also to understand the taxonomy discrepencies between various methods before using more sophisticated but also more complex methods like MSA/Core genome phylogeny.
 - For us it is also a way to quickly know the density of the genomes in RefSeq around a given target.
  
## Use

Hopefully the use is straightforward... even without [A short guide](https://github.com/jpflandrs/PkXplore/wiki/Basic-use)
And don't forget to download the results to continue the analysis with other programs like [SeaView](https://doua.prabi.fr/software/seaview).

## Limitations
- The exploratory process is done by using _one_ sequence only
- In this version the 23S database has not been given, and there are no protein databases (but the final version expected soon will contain them)
- The information layer on taxonomy is missing and will be added later
  