At the core of each GLUE project is a relational database with an extensible schema. Parvovirus-GLUE extends GLUE's core schema with additional tables and data fields. These extensions are defined **[here](https://github.com/giffordlabcvr/Parvovirus-GLUE/blob/master/glue/build/core/parvoSchemaExtensions.glue)**.

The 'sequence' table of GLUE's core schema was extended to include the following additional fields:

| Parameter            | Type      | Definition                                      |
|----------------------|-----------|-------------------------------------------------|
| *full_name*          | VARCHAR   | Full name of the virus this sequence is derived from |
| *name*               | VARCHAR   | Abbreviated name of the virus this sequence is derived from |
| *gb_create_date*     | GenBank   | GenBank creation date of the sequence           |
| *gb_update_date*     | VARCHAR   | Date of most recent GenBank update              |
| *subfamily*          | VARCHAR   | Taxonomy - virus subfamily                      |
| *supergenus*         | VARCHAR   | Taxonomy - virus supergenus (proposed)          |
| *genus*              | VARCHAR   | Taxonomy - virus genus                          |
| *clade*              | VARCHAR   | Taxonomy - virus clade                          |
| *isolate_name*       | VARCHAR   | Name of the virus isolate this sequence is derived from |
| *isolation_host*     | VARCHAR   | Species (Latin binomial) virus was isolated from |
| *length*             | INTEGER   | Length of the sequence                          |
| *pubmed_id*          | INTEGER   | PubMed ID of manuscript associated with GenBank entry |


A custom table was defined to capture isolate-associated information, as follows:


    create field isolate VARCHAR 100
    create field host_sci_name VARCHAR 100
    create field sample_date DATE
    create field place_sampled VARCHAR 100
    create field country_iso VARCHAR
    create field country VARCHAR 200
    create field collection_year INTEGER 
    create field collection_month VARCHAR
    create field collection_month_day INTEGER


| Parameter            | Type      | Definition                                      |
|----------------------|-----------|-------------------------------------------------|
| *isolate*            | VARCHAR   | Name of the isolate                             |
| *host_sci_name*      | VARCHAR   | Scientific name of the isolation species        |
| *country*            | VARCHAR   | Country where virus was isolated                |
| *country_iso*        | VARCHAR   | ISO code of country where virus was isolated    |
| *place_sampled*      | VARCHAR   | Location of sampling (state, region, or city)   |
| *collection_year*    | INTEGER   | Year virus was isolated                         |
| *collection_month*   | VARCHAR   | Month virus was isolated                        |
| *collection_month_day* | VARCHAR | Day of month virus was isolated                 |

