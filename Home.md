Welcome to the **Parvovirus-GLUE** User Guide!

### Project Overview

Parvovirus-GLUE is a specialized resource designed to support the comparative analysis of [parvovirus](https://www.sciencedirect.com/science/article/pii/S0065352718300575) genomes.

Parvoviruses are a diverse group of small DNA viruses that infect a wide range of species, including humans and animals. While many parvoviruses are significant pathogens, some are also being developed for therapeutic purposes.

This resource leverages the GLUE software framework, providing an efficient, standardized platform for analyzing viral genomes. By integrating sequences, annotations, and relational data into a comprehensive, extensible system, Parvovirus-GLUE facilitates advanced computational analysis, reducing the need for manual data handling and enabling researchers to focus on scientific discovery.

### Key Features
Key Features of Parvovirus-GLUE
-------------------------------

1.  **Comprehensive Genomic Database**: Parvovirus-GLUE integrates a curated collection of parvovirus genome sequences from various species, providing a robust foundation for comparative genomics research.

2.  **GLUE Framework Integration**: Built on the GLUE software framework, Parvovirus-GLUE offers an extensible platform for efficient, standardized, and reproducible computational genomic analysis of parvoviruses.

3.  **Standardized Data Formats**: All genomic data, including sequences, alignments, and annotations, are standardized, ensuring consistency and interoperability across analyses.

4.  **Phylogenetic Structure**: Sequence data is organized in a phylogenetically-structured manner, allowing users to explore evolutionary relationships easily.

5.  **Rich Annotations**: Annotated reference sequences enable rigorous comparative genomic analysis related to conservation, adaptation, structural context, and genotype-to-phenotype associations.

6.  **Relational Data Structure**: The GLUE framework links sequences with complex metadata, allowing for rich, context-driven queries and analyses.

7.  **Reusable Data Objects**: High-value data items, such as multiple sequence alignments, are prepared once and reused, enhancing efficiency.

8.  **Customizable Comparative Genomics Tools**: Supports customizable genomic analyses tailored to specific research questions, allowing flexibility in research design.

9.  **Reproducible Workflows**: Designed to ensure reproducibility, Parvovirus-GLUE provides a platform for sharing standardized analyses, facilitating collaboration and transparent research practices.

10. **Validation and Data Integrity**: Enforces high data integrity through cross-validation, ensuring reliable results.

11. **Standardization of Genomic Coordinates**: All sequences use the coordinate space of a chosen reference sequence, maintaining consistency across analyses.

12. **Predefined Reference Sequences**: Includes fully-annotated reference sequences for parvovirus species, serving as a reliable foundation for research.

13. **Alignment Trees**: Links alignments constructed at distinct taxonomic levels, maintaining a standardized coordinate system for easy navigation of genomic relationships.


### Getting Started

To begin using Parvovirus-GLUE for comparative genomic analysis, follow these steps:

1. **Install GLUE**: First, install the GLUE software framework, which forms the backbone of Parvovirus-GLUE. You can either opt for a native installation or use Docker, depending on your preferences and system setup.

2. **Download and Import the Core Project**: Once GLUE is installed, download the Parvovirus-GLUE core project, which contains the essential parvovirus sequences, annotations, and alignment data. After downloading, import the core project into GLUE to start working with the data.

3. **Optionally Build Genus Extensions**: Expanded sets of taxa comprehensively representing specific genera can be imported.

4. **Build additional project layers**: Parvovirus-GLUE can be extended with additional project layers, which contain specific datasets and analysis tools. For example, the Parvovirus-GLUE-EVE extension integrates endogenous viral element (EVE) sequences derived from parvoviruses.
