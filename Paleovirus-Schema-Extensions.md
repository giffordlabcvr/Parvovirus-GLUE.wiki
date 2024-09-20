**Parvovirus-GLUE-EVE** extends Parvovirus-GLUE's schema with custom tables for capturing EVE-specific data.

Schema extensions are defined in [this project build file](https://github.com/giffordlabcvr/Parvovirus-GLUE-EVE/blob/main/glue/build/core/parvoSchemaExtensionsPaleovirus.glue).

The project-specific extensions comprise two **custom tables**:

1. **locus_data**: contains EVE locus information: e.g. species, assembly, scaffold, location coordinates.

2. **refcon_data**: contains summary information for individual EVE insertions. It refers to the reference sequences constructed to represent each insertion, which reflect our best efforts to reconstruct progenitor virus sequences as they might have looked when they initially integrated into the germline of ancestral species.

Both these custom tables are linked to the main 'sequence' table via the 'sequenceID' field.