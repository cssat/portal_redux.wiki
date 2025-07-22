Annie is the MySQL database that the Child Well-Being Data Portal queries off. It's stored in CSSAT's AWS account. Annie has two main schemas, **test_annie** and **annie** (the production schema). Many of the procedures, tables, and views in both schemas are deprecated or no longer in use.

The cache tables generated in CA_ODS after processing all the data are then transferred to test_annie (through a manual process, subject to change). Some scripts can be run on test to populate the cache param tables to decrease the runtime for common parameter combinations. After some testing, the tables in test are copied to prod.

Procedures in CA_ODS and annie both utilize recursion to return results, but MySQL is more optimized to handle recursion,