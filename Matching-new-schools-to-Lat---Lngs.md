Right now code is in gis-matching branch, will be merged.

1. Ensure you have the gis_master database imported locally.

2. You may need to run the following SQL on the db to fix an issue with the SRID: SELECT UpdateGeometrySRID('schools','centroid',4326);

3. Run sql/create_gis_master_mview.sql

4. Run python manage.py match_gis_master

5. This will generate a gis_sql_<timestamp>.sql file in the 'logs' folder. Run that on the klp-coord db. This will insert the new matches into the instcoord table.

6. Will also generate two files called gis_errors_<timestamp>.txt and gis_success_<timestamp>.txt - you can inspect them to see what schools remain unmatched and what schools were matched.

7. To re-calculate boundary centroids, run 'python manage.py calculate_boundary_centroids' . This will generate a file called 'boundaries_sql_<timestamp>.sql' . Run this on the klp-coord db. There will also be a file called empty_boundaries_<timestamp>.txt . This contains a JSON array of all boundary ids that do not have boundaries calculated since they have no schools within them with known coordinates.

8. Refresh materialized views.