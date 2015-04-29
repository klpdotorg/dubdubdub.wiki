# EMS Data Import

## Putting EMS data as temporary postgresql tables

- create `data/ems/` directory at project root and put exported CSV files in it
- the id field of `tb_school.csv` should be called `id` and not `inst_id`. #FIXME
- run `./imports/importdatatodb.sh -d dubdubdub_import -t` from project root to create temporary tables and fill them with data from exported csv files. All temp table names are preceded by `ems_` and then the table name in dubdubdub. `dubdubdub_import` is a cloned database name here. Replace it with any database name.
- put cloned db name in `local_settings.py`
- `manage.py migrate`
- run `/sql/create_sequence.sql`
- run `./imports/importdatafromdb.sh -d dubdubdub_import`
- `drop materialized view mvw_dise_info_olap;`
- if your local instance's `klpdise_olap` db is not updated, download `dise_1314.pgsql` from `/home/bibhas` of production server, and then run it on `klpdise_olap`.
- `/sql/materialized_views.sql`
- `/sql/refresh_materialized_views.sql`
- 
