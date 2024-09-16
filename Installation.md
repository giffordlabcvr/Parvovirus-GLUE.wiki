1. **Install GLUE Software Framework**  If you haven't installed GLUE yet, follow the [GLUE installation instructions](http://glue-tools.cvr.gla.ac.uk/#/installation) on the GLUE website.

2. **Download the Parvovirus-GLUE Repository** Clone or download the Parvovirus-GLUE repository from the appropriate source.

3. **Load the Prebuilt Database** A prebuilt version of the Parvovirus-GLUE database is available in the repository, so you don’t need to build it locally. To load this database into your local MySQL system, use the following command, adjusting it to match your MySQL installation:

```
gunzip -c parvovirus_glue.sql.gz | /usr/local/mysql/bin/mysql --user=gluetools --password=glue12345 GLUE_TOOLS
```

If you prefer to build the project locally from scratch, follow these steps:

1. **Navigate to the Parvovirus-GLUE Directory** 

2. **Start the GLUE Command-Line Interpreter** 

3. **Build the Core Project** To build the core project run the following command:

```
   Mode path: /
   GLUE> run file buildCoreProject.glue
```

4. **Build Genus-Level Extension Projects**: This step builds genus-level extensions, expanding the project to include a broader set of parvovirus species:

```
Mode path: /
GLUE> run file buildGenusLevelProjects.glue
```

The prebuilt database allows for quick setup, while the local build process allows for more customization.
