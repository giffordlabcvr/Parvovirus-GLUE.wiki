## Endogenous Parvoviral Element (EPV) Sequences

The sequences of EPVs were recovered from whole genome sequence (WGS) assemblies via **database-integrated genome screening (DIGS)** using the [**DIGS tool**](https://giffordlabcvr.github.io/DIGS-tool/).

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

We applied a systematic nomenclature to name endogenous parvoviral elements (EPVs), following a convention originally developed for endogenous retroviruses (ERVs). Each EPV was assigned a unique identifier (ID) composed of defined components:

![EPV Nomenclature](./images/epv-nomenclature.png)


1.  **Prefix**: The classifier `EPV` (endogenous parvoviral element).

2.  **Taxon and Insertion ID**: A composite of:

    -   *(i)* the name of the virus taxonomic group to which the EPV belongs.

    -   *(ii)* a numeric ID identifying a unique insertion locus. This number is shared by orthologous loci derived from the same germline integration event.

3.  **Host Range**: A descriptor indicating the host lineage in which the EPV occurs. For species-specific insertions, this is the Latin binomial name; for orthologs present in multiple species, a broader taxonomic group name is used.

This nomenclature enables consistent identification and comparison of EPVs across species and research contexts.

**Notes:**

-   EPVs were assigned to virus taxonomic groups based on phylogenetic and genomic analyses. Where confident classification was not possible, the lowest applicable rank (e.g., subfamily *Parvovirinae*) was used.

-   Orthologous EPVs were grouped under the same numeric ID. However, some relationships may have been missed, and some groupings may inadvertently include distinct, paralogous loci.

-   When orthologs occur in multiple species, the host descriptor reflects the corresponding taxonomic group. If the group represents an unranked clade, we use the name of the closest named group at a lower rank and append the abbreviation `UR` (unranked) to indicate that no formal clade name fully captures the species set.


<br>

* * * * *

## Phylogenies

We used GLUE to implement an automated process for deriving midpoint rooted, annotated trees from the EPV-containing alignments included in our project, to reconstruct the evolutionary relationships between EPVs and related viruses.

Trees were reconstructed at distinct taxonomic levels. The current set can be viewed using the links below:

1. Recursively populated [**root**](https://github.com/giffordlabcvr/Parvovirus-GLUE-EVE/tree/master/trees/family-root) phylogeny (Rep)
2. [**Genus-level**](https://github.com/giffordlabcvr/Parvovirus-GLUE-EVE/tree/master/trees/genus-level-with-eves/) phylogenies
3. [**EPV lineage-level**](https://github.com/giffordlabcvr/Parvovirus-GLUE-EVE/tree/master/trees/eve-orthologs/) phylogenies

<br>

* * * * *
