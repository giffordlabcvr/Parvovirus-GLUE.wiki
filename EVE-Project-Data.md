## EVE Sequences

EVE sequences were recovered from whole genome sequence (WGS) assemblies via **database-integrated genome screening (DIGS)** using the [**DIGS tool**](https://giffordlabcvr.github.io/DIGS-tool/).

All data pertaining to this screen are included in this repository.

- The complete list of **vertebrate** genomes screened can be found [**here**](https://github.com/giffordlabcvr/Parvovirus-GLUE-EVE/blob/master/digs/vertebrate-genomes-screened.csv).

- The complete list of **invertebrate** genomes screened can be found [**here**](https://github.com/giffordlabcvr/Parvovirus-GLUE-EVE/blob/master/digs/invertebrate-genomes-screened.csv).

- The set of **parvovirus** polypeptide sequences used as probes can be found [**here**](https://github.com/giffordlabcvr/Parvovirus-GLUE-EVE/blob/master/digs/digs-probes-parvo.faa).

- The final set of **parvovirus** and **EPV** polypeptide sequences used as references can be found [**here**](https://github.com/giffordlabcvr/Parvovirus-GLUE-EVE/blob/master/digs/digs-reference-library/digs-reference-library-aa.fasta).

- Input parameters for screening using the [**DIGS tool**](https://giffordlabcvr.github.io/DIGS-tool/) can be found [**here**](https://github.com/giffordlabcvr/Parvovirus-GLUE-EVE/blob/master/digs/epv-screen-digs.ctl).

* * * * *

## EVE Reference Sequences

We reconstructed reference sequences for EPVs using alignments of EPV
sequences derived from the same initial germline colonisation event - i.e.
orthologous elements in distinct species, and paralogous 
elements that have arisen via intragenomic duplication of EPV sequences.

Tabular data summarising EPV loci can be found at the following links:

1. [Amdoparvoviruses](https://github.com/giffordlabcvr/Parvovirus-GLUE-EVE/blob/master/tabular/eve/parvovirinae/epv-amdo-refseqs-side-data.tsv)
2. [Erythyroparvoviruses](https://github.com/giffordlabcvr/Parvovirus-GLUE-EVE/blob/master/tabular/eve/parvovirinae/epv-erythro-refseqs-side-data.tsv)
3. [Dependoparvoviruses](https://github.com/giffordlabcvr/Parvovirus-GLUE-EVE/blob/master/tabular/eve/parvovirinae/epv-dependo-refseqs-side-data.tsv)
4. [Protoparvoviruses](https://github.com/giffordlabcvr/Parvovirus-GLUE-EVE/blob/master/tabular/eve/parvovirinae/epv-proto-refseqs-side-data.tsv)
5. [Ichthamaparvoviruses](https://github.com/giffordlabcvr/Parvovirus-GLUE-EVE/blob/master/tabular/eve/hamaparvovirinae/epv-ichthama-refseqs-side-data.tsv)

Consensus/reference nucleotide sequences (FASTA format) for EPV loci can be found at the following links/directories:

1. [Amdoparvoviruses](https://github.com/giffordlabcvr/Parvovirus-GLUE-EVE/tree/master/sources/genus/amdo/fasta-refseqs-amdo-epv)
2. [Erythyroparvoviruses](https://github.com/giffordlabcvr/Parvovirus-GLUE-EVE/blob/master/sources/genus/erythro/fasta-refseqs-erythro-epv)
3. [Dependoparvoviruses](https://github.com/giffordlabcvr/Parvovirus-GLUE-EVE/blob/master/sources/genus/dependo/fasta-refseqs-dependo-epv)
4. [Protoparvoviruses](https://github.com/giffordlabcvr/Parvovirus-GLUE-EVE/blob/master/sources/genus/proto/fasta-refseqs-proto-epv)
5. [Ichthamaparvoviruses](https://github.com/giffordlabcvr/Parvovirus-GLUE-EVE/blob/master/sources/genus/ichthama/fasta-refseqs-ichthama-epv)

<br>

* * * * *

## EPV Nomenclature

We have applied a systematic approach to naming EPVs, following a convention developed for [**endogenous retroviruses (ERVs)**](https://retrovirology.biomedcentral.com/articles/10.1186/s12977-018-0442-1). Each element was assigned a unique identifier (ID) constructed from a defined set of components.

![EPV Nomenclature](./images/epv-nomenclature.png)

The **first component** is the classifier ‘EPV’ (endogenous parvovirus element).

The **second component** is a composite of two distinct subcomponents separated by a period:

(i) the name of taxonomic group to which the EPV belongs.  
(ii) a numeric ID that uniquely identifies the insertion. The numeric ID is an integer identifying a unique insertion locus that arose as a consequence of an initial germline infection. Thus, orthologous copies in different species are given the same number.

The **third component** of the ID defines the set of host species in which the ortholog occurs.

This systematic naming approach facilitates clear identification and comparison of EVEs across different species and research contexts.

**Please note the following**: 

1. EVEs were assigned to virus taxonomic groups as accurately as possible based on phylogenetic/genomic analysis. For EVEs that could not be confidently assigned to a subgroup, the lowest taxonomic rank possible for the EVE type is given (e.g. subfamily *Parvovirinae*).
2. We grouped sets of orthologous EVEs using shared numeric IDs. However, some orthologous relationships might have been missed, and some EVEs may have been incorrectly grouped as orthologs when they are actually distinct, paralogous loci. 
3. When EVEs occur in a single species, the corresponding Latin binomial species name is provided. When EVEs occur as orthologs in multiple species, we provide the taxonomic name of the species group. If the species set corresponds to an unranked clade, we use the name of the closest named group at a lower rank and add the abbreviation 'UR' (unranked) to indicate that no named clade perfectly captures the range of species in which the EVE is found.

<br>

* * * * *

## EPV and EPV-Parvovirus Phylogenies

We used GLUE to implement an automated process for deriving midpoint rooted, annotated trees from the EPV-containing alignments included in our project, to reconstruct the evolutionary relationships between EPVs and related viruses.

Trees were reconstructed at distinct taxonomic levels:

1. Recursively populated [**root**](https://github.com/giffordlabcvr/Parvovirus-GLUE-EVE/tree/master/trees/family-root) phylogeny (Rep)
2. [**Genus-level**](https://github.com/giffordlabcvr/Parvovirus-GLUE-EVE/tree/master/trees/genus-level-with-eves/) phylogenies
3. [**EPV lineage-level**](https://github.com/giffordlabcvr/Parvovirus-GLUE-EVE/tree/master/trees/eve-orthologs/) phylogenies

<br>

* * * * *
