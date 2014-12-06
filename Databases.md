### List of all databases used in the dubdubdub app and what they contain

 - **ang_infra** : holds infrastructure info from anganwadis

 - **apmdm** : Holds mid-day mean info

 - **dise_all** : DISE info

 - **dise_olab** : DISE also (?)

 - **electedrep_new** : DB to hold data of elected reps (MPs / MLAs)

 - **klp-coord** : Holds geo coords for klp schools (?)

 - **klpdise_olap** : @iambibhas, what is this? :)

 - **klpsys** : Share your story DB

 - **libinfra** : Data about library infrastructure

 - **library** : (also data about library?)

 - **libreading** : Data about book borrowing, etc. (?)

 - **spatial** : Spatial data for elected rep boundaries

 - **dubdubdub** / **klpwww_ver4** : Main DB that holds data of Django app + materialized views to other DBs. This is the DB that we query from the django app. In the old vagrant box, was called klpwww_ver4, now should be called "dubdubdub"