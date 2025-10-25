# Basic use

This website has been initially designed in the aim to teach/learn the basis of phylogeny. This chapter is only a very short explanation and you must follow your teacher instructions first. We will use Chromium as web-browser (some other may also work).

More technical informations on [GitHub page](https://github.com/jpflandrs/PkXplore) and the [previous page](https://github.com/jpflandrs/PkXplore/wiki)

A first lesson : [understanding the methodology of phylogeny reconstruction](https://github.com/jpflandrs/PkXplore/wiki/Discovery/)

## Select a bank

Depending of your working schedule, you have to select the "bank" : a database of sequences extracted from RefSeq (Bacteria prefix is "Bac") or from RefSeq and Genbank (for Archaea prefix is "Arc"). Current banks have been build (Sept 27 2025) from a downloading from Genbank and Refseq done in the last week of July 2025.

The proteins are only containing Bacteria data (prefix is "Bac"), the 16S, 23S and 5S contains both Bacteria and Archaea. 
TRECS is an acronym for Type+Representative[Reference]+Complete+Scaffold. 

We select the sequences from their quality: 
* Reference or Representative (R) are selected by the NCBI on the basis of the genome assembly quality and representativity
* Complete genome (G) are expected to be of good quality as the assembly has been successful
* Chromosome (C) is of low signification (may be complete, but may be not...)
* The confidence for Contig (U) and Scaffold is lower (S)
* Sequences quoted "U" are of the _lowest quality_. 
Some additional categories are 
* in Ensembl! (E)
* in GTDB (D)
 
But also for their representativity
* Type strain is like a prototype of a species and is described during the initial publication of the species. It may not be well chosen and may not be at the center of the currently identified strains. In most of the cases T has a good value. Unfortunately the quality of the genomes may be low.
* Representative genomes are both taxonomically accurate and of the best quality available.
* A selection of TERGS sequences = Type Strains or From Ensembl! or Representative or (declared as) complete Genome or "S" scaffold.

The prefix "c" identifies a bank containing _also_ "candidatus" (or candidate) species, group on prokaryotes being at a given taxonomy level but currently uncultivated. Note that this identification may vary and this is why we built this special Blast bank. 

Banks are from Archaea ("Arc") or Bacteria ("Bac") and are "global" (whole collection) or "sans_c" (without candidatus) and the sequences are either selected on a quality/representativity basis ("TREG") or without selection ("nonSelection")

## Select the number of recruited sequences

The first phase uses NCBI Blast. Blast detect similarities between the query and a database of sequences. Here we study only the nucleic sequence of a given protein or, more frequently the sequence of ribosomal RNA (as DNA, called rDNA).

Blast results are sorted by  “expect value” (E-values) that estimates how many matches would have occurred at a given score by chance. Here we can select from 30 to 70 sequences from the database that share "some" similarities with the query.

Depending of your work you will have to choose a different number of recruited sequences

## Submit

And wait... 
* Blast outputs are quickly obtained. Then the sequences to be studied further are collected and a first picture is obtained : the unaligned collection of the sequences (query first).  

* Alignment (obtained by MAFFT) is slower but you will obtain the picture of the alignement.

* Trimming is very primitive but well adapted to the quality of the alignment: columns containing a majority of gaps (in black) are suppressed (see the new picture without too much black areas).

* Phylogeny of the sequences is reconstructed very rapidly by using a Neighbor-joining procedure and the Kimura model by using rapidNJ. The tree is rendered through Phangorn (mid-point Rooting) and Ape.  Note that the values on the branches are Bootstrap values. Interpretation of these values is mandatory in your phylogeny exercices.

## Correct the zone of interest

You may choose a part of the alignment to eliminate "strange" observations (sometimes at the end) but this is challenging because you may loss toot much signal (refer to your lectures).

This is also a way to get an experimental demonstration of the influence of signal amont on phylogeny.

## Download the results

This may not work with some browser and the recommended browsers are bases on Chromium (as we use Chromium during these tutorials).