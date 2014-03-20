API endpoints are broadly classified based on the Entities:
(Note: the URL structure is not very well thought. We can always change it. Unless otherwise noted, all response is JSON.)

## Schools
1. GET /api/schools/list. Returns all the school name and IDs.
2. GET /api/schools/info. Returns the following for each school.
  * DISE Code 
  * Type
  * Management
  * Category
  * Address
  * Photos
3. GET /api/schools/dise/<year>. Returns all the DISE variables. 
4. GET /api/schools/school/<id>. Return everything in 2 for a particular school.
5. GET /api/schools/bounds/<bounds>. Return all schools within the bounding box.
6. GET /api/schools/district/<district_name>. Return all schools within a district.

## Geo.
1. School points
2. District/Block/Cluster heirarchy. 
3. PIN
4. MP/MLA and other administrative boundaries.

## Users.
1. New users
2. Profiles
3. Login, Logout.

## Reports.
1. Fetch reports based on hierarchy

## Assessments
1. 