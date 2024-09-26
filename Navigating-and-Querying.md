### Project Interaction Overview for GLUE Users

GLUE provides a *command-line interface* for interacting with the Parvovirus-GLUE project database, executing bioinformatics functions, and exporting results. This page explains how to navigate the GLUE environment, perform database queries, and export the data for further analysis.

### 1\. The GLUE Engine and Command Layer

The **GLUE engine** is a powerful tool for managing virus sequence data resources. Its command layer serves as the public interface, enabling users to manipulate data, extend the project's data schema, and integrate bioinformatics tools such as BLAST, RAxML, and MAFFT into their workflows.

Projects within GLUE are structured according to an underlying [data model](https://github.com/giffordlabcvr/Parvovirus-GLUE/wiki/Core-Schema), and users interact with data objects using a command-line interface (the GLUE console).

The GLUE console operates based on the mode path, which reflects the current position within the data model. Depending on your position in the data model, different commands become available.

For example, in the root mode path (i.e. `Mode path: /`), the list command is available for listing projects.

```
Mode path: /
GLUE> list project 
+==============+========================================+
|     name     |              description               |
+==============+========================================+
| parvoviridae | A GLUE project for the Parvoviridae    |
+==============+========================================+
Projects found: 1

```
