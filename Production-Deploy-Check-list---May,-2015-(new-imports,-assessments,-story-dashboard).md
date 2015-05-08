### New Imports

 - Run migrations
 - Run import scripts - see: https://github.com/klpdotorg/dubdubdub/wiki/Import-Scripts


### Assessment Aggregations
  - Run sql/assessment-aggregates.sql and then sql/fillassessmentaggregates.sql


### Story Dashboard
  - Run migrations
  - REMEMBER TO TURN OFF EMAILS FOR SHARE YOUR STORY
  - Run all story imports as per https://github.com/klpdotorg/dubdubdub/wiki/SYS-Import-Scripts (To keep all the files required for this organized / in one place)
  - Remember to turn emails back on :)


### Import SDMC / BVS meeting PDFs
  - python manage.py import_meeting_pdfs --dir=/full/path/to/pdf/dir


### Import Library DB
  - Take backup of current library db
  - Replace with library db from staging
  - Re-run materialized views