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

## Sequence Data

In the core project, a single 'master' reference sequence has been defined to represent each parvoviral genus recognized by the [ICTV](https://ictv.global/report_9th/ssDNA/Parvoviridae).

Tabular data summarising these reference sequences can be found [here](https://github.com/giffordlabcvr/Parvovirus-GLUE/blob/master/tabular/core/parvo-ncbi-refseqs-side-data.tsv).

We explicitly defined the locations of genome features on master reference sequences ([**see here**](https://github.com/giffordlabcvr/Parvovirus-GLUE/blob/master/glue/build/core/parvoExplicitRefseqFeatureLocations.glue)).

### Subfamily Parvovirinae Master Reference Sequences

* * * * * 

- **_Protoparvovirus_**: Carnivore protoparvovirus 1 ([**NC_001539**](https://www.ncbi.nlm.nih.gov/nuccore/NC_001539))
- **_Aveparvovirus_**: Chicken parvovirus ([**NC_024452**](https://www.ncbi.nlm.nih.gov/nuccore/NC_024452))
- **_Amdoparvovirus_**: Carnivore amdoparvovirus 1 ([**NC_001662**](https://www.ncbi.nlm.nih.gov/nuccore/NC_001662))
- **_Erythroparvovirus_**: Human parvovirus B19 ([**NC_000883**](https://www.ncbi.nlm.nih.gov/nuccore/NC_000883))
- **_Dependoparvovirus_**: Adeno-associated virus 2 ([**NC_001401**](https://www.ncbi.nlm.nih.gov/nuccore/NC_001401))
- **_Copiparvovirus_**: Bovine parvovirus 2 ([**NC_006259**](https://www.ncbi.nlm.nih.gov/nuccore/NC_006259)) Bovine parvovirus 2
- **_Bocaparvovirus_**: Bovine parvovirus ([**NC_001540**](https://www.ncbi.nlm.nih.gov/nuccore/NC_001540))
- **_Tetraparvovirus_**: Human parvovirus 4 ([**NC_007018**](https://www.ncbi.nlm.nih.gov/nuccore/NC_007018))
- **_Artiparvovirus_**: Artibeus jamaicensis parvovirus 1 ([**NC_016752**](https://www.ncbi.nlm.nih.gov/nuccore/NC_016752))

### Subfamily Hamaparvovirinae Master Reference Sequences

* * * * * 

- **_Chaphamaparvovirus_**: Porcine parvovirus 7 ([**NC_040562**](https://www.ncbi.nlm.nih.gov/nuccore/NC_040562))
- **_Ichthamaparvovirus_**: Syngnathus scovelli chapparvovirus ([**MN049932**](https://www.ncbi.nlm.nih.gov/nuccore/MN049932))
- **_Brevidensoparvovirus_**: Aedes albopictus densovirus 2 ([**NC_004285**](https://www.ncbi.nlm.nih.gov/nuccore/NC_004285))
- **_Penstyldensoparvovirus_**: Infectious hypodermal and hematopoietic necrosis virus ([**NC_002190**](https://www.ncbi.nlm.nih.gov/nuccore/NC_002190))

### Subfamily Densoparvovirinae Master Reference Sequences

* * * * * 

- **_Ambidensovirus_**: Junonia coenia densovirus ([**NC_004284**](https://www.ncbi.nlm.nih.gov/nuccore/NC_004284))
- **_Aquambidensovirus_**: Asteroid aquambidensovirus 1 ([**NC_038532**](https://www.ncbi.nlm.nih.gov/nuccore/NC_038532))
- **_Blattambidensovirus_**: Blattodean blattambidensovirus 1 ([**NC_005041**](https://www.ncbi.nlm.nih.gov/nuccore/NC_005041))
- **_Diciambidensovirus_**: Hemipteran diciambidensovirus 1 ([**NC_030296**](https://www.ncbi.nlm.nih.gov/nuccore/NC_030296))
- **_Hemiambidensovirus_**: Dysaphis plantaginea densovirus ([**NC_034532**](https://www.ncbi.nlm.nih.gov/nuccore/NC_034532))
- **_Iteradensoparvovirus_**: Lepidopteran iteradensovirus 1 ([**NC_003346**](https://www.ncbi.nlm.nih.gov/nuccore/NC_003346))
- **_Miniambidensovirus_**: Orthopteran miniambidensovirus 1 ([**NC_022564**](https://www.ncbi.nlm.nih.gov/nuccore/NC_022564))
- **_Muscambidensovirus_**: Haematobia irritans densovirus ([**MK643151**](https://www.ncbi.nlm.nih.gov/nuccore/MK643151))
- **_Pefuambidensovirus_**: Blattodean pefuambidensovirus 1 ([**NC_000936**](https://www.ncbi.nlm.nih.gov/nuccore/NC_000936))
- **_Protoambidensovirus_**: Dipteran protoambidensovirus 1 ([**MK722617**](https://www.ncbi.nlm.nih.gov/nuccore/MK722617))
- **_Scindoambidensovirus_**: Hemipteran scindoambidensovirus 1 ([**NC_004289**](https://www.ncbi.nlm.nih.gov/nuccore/NC_004289))


* * * * * 
