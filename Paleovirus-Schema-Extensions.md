**Parvovirus-GLUE-EVE** extends Parvovirus-GLUE's **[core schema](https://github.com/giffordlabcvr/Parvovirus-GLUE/wiki/Core-Schema)** with custom tables for capturing EVE-specific data.

These **[schema extensions](https://github.com/giffordlabcvr/Parvovirus-GLUE/wiki/Core-Project-Schema-Extensions)** are defined in **[this project build file](https://github.com/giffordlabcvr/Parvovirus-GLUE-EVE/blob/main/glue/build/core/parvoSchemaExtensionsPaleovirus.glue)**.

The project-specific extensions comprise two **custom tables**:

1. **locus_data**: contains EVE locus information: e.g. species, assembly, scaffold, location coordinates.

2. **refcon_data**: contains summary information for individual EVE insertions. It refers to the reference sequences constructed to represent each insertion, which reflect our best efforts to reconstruct progenitor virus sequences as they might have looked when they initially integrated into the germline of ancestral species.

Both these custom tables are linked to the main 'sequence' table via the 'sequenceID' field.

Thus, the **sequence** table of GLUE's core schema was extended to include the following additional fields:

| Parameter            | Type      | Definition                                      |
|----------------------|-----------|-------------------------------------------------|
| *refcon_data*        | LINK      | Link to the refcon_data table containing consensus/reference sequence data |
| *locus_data*         | LINK      | Link to the locus_data table containing locus-specific information          |

### Refcon Data table

A custom table was defined to capture reference/consensus sequence-associated information, as follows:

| Parameter                  | Type      | Definition                                      |
|----------------------------|-----------|-------------------------------------------------|
| *locus_numeric_id*          | VARCHAR   | Numeric identifier for the locus                |
| *host_group_taxlevel*       | VARCHAR   | Taxonomic level of the host group (e.g., genus, species) |
| *host_group_name*           | VARCHAR   | Scientific name of the host group                |
| *num_species*               | INTEGER   | Number of species with the insertion            |
| *nearest_upstream_orf*      | VARCHAR   | Nearest upstream open reading frame (ORF)        |
| *nearest_downstream_orf*    | VARCHAR   | Nearest downstream open reading frame (ORF)      |
| *human_chr*                 | VARCHAR   | Human chromosome containing the insertion        |
| *intergenic*                | BOOLEAN   | Whether the insertion is intergenic              |
| *intronic*                  | BOOLEAN   | Whether the insertion is intronic                |

### Locus Data table

A custom table was defined to capture EFV locus-associated information, as follows:

| Parameter                  | Type      | Definition                                      |
|----------------------------|-----------|-------------------------------------------------|
| *locus_name*               | VARCHAR   | Name of the locus                               |
| *locus_numeric_id*         | INTEGER   | Numeric identifier for the locus                |
| *scaffold*                 | VARCHAR   | Scaffold or chromosome on which the locus resides |
| *start_position*           | INTEGER   | Start position of the locus on the scaffold     |
| *end_position*             | INTEGER   | End position of the locus on the scaffold       |
| *orientation*              | VARCHAR   | Orientation of the locus (plus or minus strand) |
| *host_sci_name*            | VARCHAR   | Scientific name of the host organism            |
| *host_class*               | VARCHAR   | Taxonomic class of the host                     |
| *host_genus*               | VARCHAR   | Taxonomic genus of the host                     |
| *host_superorder*          | VARCHAR   | Taxonomic superorder of the host                |
| *host_order*               | VARCHAR   | Taxonomic order of the host                     |
| *host_family*              | VARCHAR   | Taxonomic family of the host                    |
