## Overview

The Parvovirus-GLUE **core project** provides a minimal set of essential data components for performing comparative genomic analysis of parvoviruses.

The data items included in the core project are:

1. A set of parvovirus **[genome feature definitions](#Genome-features)** covering all genera.

2. An annotated **[reference genome sequence for each parvovirus genus](#Sequence-Data)** (i.e. one species per genus).

3. A **[hierarchically arranged set of multiple sequence alignments](#Alignment-Tree)** representing sequence homology among parvovirus reference sequences.


* * * * *

## Genome Features



Parvovirus-GLUE** defines a [standard set of genome features](https://github.com/giffordlabcvr/Parvovirus-GLUE/blob/master/glue/build/core/parvoFeatures.glue) for parvoviruses and [defines the locations](https://github.com/giffordlabcvr/Parvovirus-GLUE/blob/master/glue/build/core/parvoExplicitRefseqFeatureLocations.glue) of these genome features on [genus master reference sequences](https://github.com/giffordlabcvr/Parvovirus-GLUE/wiki/Reference-Sequences). 

Parvoviruses have linear, single-stranded DNA genomes ~5 kilobases (kb) in length. They are typically very compact and generally exhibit the same basic genetic organisation comprising two major gene cassettes, one (**Rep/NS**) that encodes the non-structural proteins, and another (**Cap/VP**) that encodes the structural coat proteins of the virion.

![CPV genome](images/cpv-genome.png)

> A schematic representation of the canine parvovirus (CPV) genome. NS=non-structural; VP=capsid; PLA2=phospholipase A2; ITR=inverted terminal repeat; Kb=kilobases

Some species and genera encode additional polypeptide gene products adjacent to these genes or overlapping them in alternative reading frames.

The genome is flanked at the 3' and 5' ends by palindromic **inverted terminal repeat (ITR)** sequences that are the only *cis* elements required for replication.

* * * * *

## EVE Sequence Data

EVE sequences were recovered from whole genome sequence (WGS) assemblies via **database-integrated genome screening (DIGS)** using the [**DIGS tool**](https://giffordlabcvr.github.io/DIGS-tool/).

All data pertaining to this screen are included in this repository.

- The complete list of **vertebrate** genomes screened can be found [**here**](https://github.com/giffordlabcvr/Parvovirus-GLUE-EVE/blob/master/digs/vertebrate-genomes-screened.csv).

- The complete list of **invertebrate** genomes screened can be found [**here**](https://github.com/giffordlabcvr/Parvovirus-GLUE-EVE/blob/master/digs/invertebrate-genomes-screened.csv).

- The set of **parvovirus** polypeptide sequences used as probes can be found [**here**](https://github.com/giffordlabcvr/Parvovirus-GLUE-EVE/blob/master/digs/digs-probes-parvo.faa).

- The final set of **parvovirus** and **EPV** polypeptide sequences used as references can be found [**here**](https://github.com/giffordlabcvr/Parvovirus-GLUE-EVE/blob/master/digs/digs-reference-library/digs-reference-library-aa.fasta).

- Input parameters for screening using the [**DIGS tool**](https://giffordlabcvr.github.io/DIGS-tool/) can be found [**here**](https://github.com/giffordlabcvr/Parvovirus-GLUE-EVE/blob/master/digs/epv-screen-digs.ctl).
