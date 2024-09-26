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



### 2\. Navigating GLUE Projects

-   **Navigating into Data Objects:**  You can navigate into a specific data object, such as the parvoviridae project, via the GLUE console. For example, if you type the following command and press return, the mode path will update accordingly:

```
Mode path: /
GLUE> project parvoviridae
OK
Mode path: /project/parvoviridae
```

Under this mode path, tab command completion reveals new options for the list command, reflecting the data model.

```
GLUE> list 
alignment           almt-member         custom-table-row    feature             
feature-location    format              member-floc-note    module              
reference           sequence            source              var-almt-note       
variation  
```

For example, alignments can be listed with the following command:

```
Mode path: /
GLUE> project parvoviridae list alignment -s parent.displayName name displayName clade_category parent.displayName 
+===============================+============================+================+============================+
|             name              |        displayName         | clade_category |     parent.displayName     |
+===============================+============================+================+============================+
| AL_SUBFAMILY_Densovirinae     | Subfamily Densovirinae     | Subfamily      | Family Parvoviridae        |
| AL_SUBFAMILY_Hamaparvovirinae | Subfamily Hamaparvovirinae | Subfamily      | Family Parvoviridae        |
| AL_SUBFAMILY_Parvovirinae     | Subfamily Parvovirinae     | Subfamily      | Family Parvoviridae        |
| AL_GENUS_Ambidenso            | Ambidensoparvovirus        | Genus          | Subfamily Densovirinae     |
| AL_GENUS_Aquiambidenso        | Aquiambidensovirus         | Genus          | Subfamily Densovirinae     |
| AL_GENUS_Blattambidenso       | Blattambidensovirus        | Genus          | Subfamily Densovirinae     |
| AL_GENUS_Iteradenso           | Iteradensoparvovirus       | Genus          | Subfamily Densovirinae     |
| AL_GENUS_Miniambidenso        | Miniambidensovirus         | Genus          | Subfamily Densovirinae     |
| AL_GENUS_Pefuambidenso        | Pefuambidensovirus         | Genus          | Subfamily Densovirinae     |
| AL_GENUS_Protoambidenso       | Protoambidensovirus        | Genus          | Subfamily Densovirinae     |
| AL_GENUS_Scindoambidenso      | Scindoambidensovirus       | Genus          | Subfamily Densovirinae     |
| AL_GENUS_Brevidenso           | Brevidensoparvovirus       | Genus          | Subfamily Hamaparvovirinae |
| AL_GENUS_Hepandenso           | Hepandensoparvovirus       | Genus          | Subfamily Hamaparvovirinae |
| AL_GENUS_Penstyldenso         | Penstyldensoparvovirus     | Genus          | Subfamily Hamaparvovirinae |
| AL_SUPERGENUS_Chaph_Ichth     | Supergenus Chap-Icth       | Supergenus     | Subfamily Hamaparvovirinae |
| AL_SUPERGENUS_Amdo_Proto      | Supergenus Amdo-Proto      | Supergenus     | Subfamily Parvovirinae     |
| AL_SUPERGENUS_Ave_Boca        | Supergenus Ave-Boca        | Supergenus     | Subfamily Parvovirinae     |
| AL_SUPERGENUS_DECTA           | Supergenus DECTA           | Supergenus     | Subfamily Parvovirinae     |
| AL_GENUS_Amdo                 | Amdoparvovirus             | Genus          | Supergenus Amdo-Proto      |
| AL_GENUS_Proto                | Protoparvovirus            | Genus          | Supergenus Amdo-Proto      |
| AL_GENUS_Ave                  | Aveparvovirus              | Genus          | Supergenus Ave-Boca        |
| AL_GENUS_Boca                 | Bocaparvovirus             | Genus          | Supergenus Ave-Boca        |
| AL_GENUS_Chaphama             | Chaphamaparvovirus         | Genus          | Supergenus Chap-Icth       |
| AL_GENUS_Ichthama             | Ichthamaparvovirus         | Genus          | Supergenus Chap-Icth       |
| AL_GENUS_Arti                 | Artiparvovirus             | Genus          | Supergenus DECTA           |
| AL_GENUS_Copi                 | Copiparvovirus             | Genus          | Supergenus DECTA           |
| AL_GENUS_Dependo              | Dependoparvovirus          | Genus          | Supergenus DECTA           |
| AL_GENUS_Erythro              | Erythroparvovirus          | Genus          | Supergenus DECTA           |
| AL_GENUS_Tetra                | Tetraparvovirus            | Genus          | Supergenus DECTA           |
+===============================+============================+================+============================+
Alignments found: 29

```

We can also navigate into alignment objects, as shown here:

```
Mode path: /project/parvoviridae
GLUE> alignment AL_GENUS_Proto
OK
Mode path: /project/parvoviridae/alignment/AL_GENUS_Proto
```

This will make new command options available - as revealed by tab command completion:

```
Mode path: /project/parvoviridae/alignment/AL_GENUS_Proto
GLUE> 
add                amino-acid         clear              commit             config             
console            count              data-util          demote             derive             
descendent-tree    exit               export             extract            file-util          
glue-engine        help               list               member             new-context        
project-mode       quit               remove             render-object      root-mode          
run                score              set                show               unset              
variation          web-list           
```


