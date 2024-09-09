The sequence data in this project are organised into multiple distinct sources. Each source contains data in either GenBank XML or plain FASTA format. The type of data is indicated by the name of the source (all GenBank XML sources contain 'ncbi' in the name).

The following NCBI-derived sources are included in the project:

- [**ncbi-refseqs**](https://github.com/giffordlabcvr/Parvovirus-GLUE/blob/master/sources/core/ncbi-refseqs): Core project master reference sequences (one per parvovirus genus)
- [**ncbi-refseqs-amdo**](https://github.com/giffordlabcvr/Parvovirus-GLUE/blob/master/sources/genus/amdo/ncbi-refseqs-amdo): Amdoparvovirus
- [**ncbi-refseqs-proto**](https://github.com/giffordlabcvr/Parvovirus-GLUE/blob/master/sources/genus/proto/ncbi-refseqs-proto): Protoparvovirus
- [**ncbi-refseqs-boca**](https://github.com/giffordlabcvr/Parvovirus-GLUE/blob/master/sources/genus/boca/ncbi-refseqs-boca): Bocaparvovirus
- [**ncbi-refseqs-ave**](https://github.com/giffordlabcvr/Parvovirus-GLUE/blob/master/sources/genus/ave/ncbi-refseqs-ave): Aveparvovirus
- [**ncbi-refseqs-tetra**](https://github.com/giffordlabcvr/Parvovirus-GLUE/blob/master/sources/genus/tetra/ncbi-refseqs-tetra): Tetraparvovirus
- [**ncbi-refseqs-copi**](https://github.com/giffordlabcvr/Parvovirus-GLUE/blob/master/sources/genus/copi/ncbi-refseqs-copi): Copiparvovirus
- [**ncbi-refseqs-erythro**](https://github.com/giffordlabcvr/Parvovirus-GLUE/blob/master/sources/genus/erythro/ncbi-refseqs-erythro): Erythroparvovirus
- [**ncbi-refseqs-dependo**](https://github.com/giffordlabcvr/Parvovirus-GLUE/blob/master/sources/genus/dependo/ncbi-refseqs-dependo): Dependoparvovirus

GenBank XML files are imported into this project directly from [NCBI GenBank](https://www.ncbi.nlm.nih.gov/genbank/) using [an appropriately configured version](https://github.com/giffordlabcvr/Parvovirus-GLUE/blob/master/modules/core/parvoGenbankXmlPopulator.xml) of GLUE's 'GenBankPopulator' module and are uniquely identified within this project by their GenBank accession numbers.
