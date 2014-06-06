2. GET /api/v:version/schools/info. Returns following for 50 schools. Paginated.
  * Photos - Hash comes from tb_sys_images table in klpsys database. The pictures are saved in uploaded_images/school_pics_hash/. The hash is created using the content of the image and the school ID. Did some ImageMagik.
  * [x] MLA Constituency 
  * [x] MLA Details - comes from vw_electedrep_master.
  * [x] MP Constituency
  * [x] MP Details - comes from vw_electedrep_master.
  * [x] Ward
  * [x] Corporator Details # where to get it?

6. GET /api/v:version/schools/school/:id/demographics. Return the following for a particular school
  * Academic year # of what?
  * Number of Girls # where to get this
  * Number of Boys # where to get this
  * Number of Students # where to get this
  * Mother Tongue Profile - ``` "school_mt_tb": {"Urdu": 3, "Others": 0, "Tamil": 4, "Telugu": 2, "Kannada": 79}``` # from assesment?
      * Mother tongue options

    klpwww_ver4=# select * from tb_institution_agg where id=33707;

   |   id   |     name     | bid  |  sex   |   mt    | num| 
   |--------|--------------|------|--------|---------|----|
   |  33707 | VIDHYANAGARA | 8789 | male   | kannada |   4|
   |  33707 | VIDHYANAGARA | 8789 | male   | urdu    |   1|
   |  33707 | VIDHYANAGARA | 8789 | male   | telugu  |   1|
   |  33707 | VIDHYANAGARA | 8789 | female | kannada |   7|
   |  33707 | VIDHYANAGARA | 8789 | female | urdu    |   1|
   |  33707 | VIDHYANAGARA | 8789 | female | tamil   |   1|
   |  33707 | VIDHYANAGARA | 8789 | female | telugu  |   3|
    (7 rows)

7. GET /api/v:version/schools/school/:id/programmes. Return the following

    Assessments - "assessments": "Remedial_Math-Level2|2008|3|Akshara Foundation,English|2010|15|Akshara Foundation,Reading|2006|1|Akshara Foundation" - @meghaklp help us make sense of this please?

8. GET /api/v:version/schools/school/:id/finance. # where are these data? A: DiseInfo

    School Grant (SG)
    Teacher Learning Material Grant (TLM)
    School Maintenance Grant (SMG)
    SG Expenditure in DISE
    TLM Expenditure in DISE
    Classroom Count - string (example - "With more than 3 classrooms") @meghaklp need clarity.
    Teacher Count # School -> StudentGroup -> Teacher?
    SG Recieved in DISE
    TLM Recieved in DISE

 - Dise has `sg_recd, sg_expnd, tlm_recd, tlm_expnd, ffs_recd, ffs_expnd` but they are yearly. Specify year or send as param.

9. GET /api/v:version/schools/school/:id/infrastructure

    Number of Girls
    Number of Boys
    Student Count
    Teacher Count
    Number of books in DISE
    Lowest Class
    Highest Class
    Classroom count
    Type
    Status
    DISE RTE details
        Mid-day meal facilities
            Number of days meals were served last year.
            Number of boys opting for meals
            Number of girls opting for meals
            Number of meals served last year
        SDMC Detials
            Number of female Local leaders
            Number of male Local leaders
            Number of male members
            Number of male parent-members
            Has the SDMC been constituted?
            Number of meetings held last year
            Number of female members
    DISE Facility
        Toilet Facilities
            Has Common Toilets
            Has Separate Toilets for Girls
        Basic Infrastructure (yes/no)
            Is in a Rent-free Pucca Building
            Has a ramp for disabled children
            Has a Playground
            Has Secure Boundary walls
            Has a Separate Room for the Head Master
            Has Classrooms That Need No Repairs
            Has Electricity Supply
        Learning Environment
            Has Blackboards for all Classrooms
            Has a Computer Lab
            Has a Library with Books
        Nutrition and Hygiene
            Has Drinking Water Facilities
            Has Mid-day Meal facility
            Had a medical camp in the previous year

10. GET /api/v:version/schools/school/:id/library

    Library Reading Patterns (This is from the Library DB/VW, This is a 3D matrix of data, not sure how to describe this)
    Number of books borrowed / read per level (GROWBY, ie, Green, Red... Green being lowest level of difficulty) per month per class
        Number of books borrowed / read per language per month per class
        Number of books in the library as per DISE (We don't show this today, but we could)

    class Libinfra(BaseModel):
        #QUESTION: should this be a OneToOneField?
        school = models.ForeignKey('School', db_column='sid', primary_key=True)