Right now code is in gis-matching branch, will be merged.

1. Ensure you have the gis_master database imported locally.

2. You may need to run the following SQL on the db to fix an issue with the SRID: SELECT UpdateGeometrySRID('schools','centroid',4326);

3. Run sql/create_gis_master_mview.sql

4. Run python manage.py match_gis_master

5. This will generate a gis_sql.sql file in the project root. Run that on the klp-coord db. This will insert the new matches into the instcoord table.

6. Will also generate two files called gis_errors.txt and gis_success.txt - you can inspect them to see what schools remain unmatched and what schools were matched.