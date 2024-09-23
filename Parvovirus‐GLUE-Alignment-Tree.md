Parvovirus-GLUE makes use of GLUE's [[Alignment Tree]] data structure.

In GLUE, a **constrained MSA** is an multiple sequence alignment (MSA) in which the coordinate space is defined by a selected reference sequence. 

GLUE projects have the option of using a data structure called a **constrained alignment tree** to link constrained MSAs representing different taxonomic levels, via their common reference sequences.

For the highest taxonomic levels (i.e. at the root) we aligned only the most conserved regions of the genome, whereas for the lower taxonomic levels (i.e. within and below genus level) we aligned complete coding sequences. 

The root alignment contains reference sequences for major clades, whereas all children of the root inherit at least one reference from their immediate parent. Thus, all alignments are linked to one another via our chosen set of master reference sequences.

![Parvovirus alignment tree](./images/parvo-msa-tree.jpg) 

> The schematic figure above shows the 'alignment tree' data structure currently implemented in Parvovirus-GLUE. For the highest taxonomic levels (i.e. at the root) we aligned only the most conserved regions of the genome, whereas for the lower taxonomic levels (i.e. within and below genus level) we aligned complete coding sequences. We used an alignment tree data structure to link these alignments, via a set of common reference sequences. The root alignment contains reference sequences for major clades, whereas all children of the root inherit at least one reference from their immediate parent. Thus, all alignments are linked to one another via our chosen set of master reference sequences. 