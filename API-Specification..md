API endpoints are broadly classified based on the Entities:
(Note: the URL structure is not very well thought. We can always change it. Unless otherwise noted, all response is JSON.)

## Schools
1. /api/schools/list
GET. Returns all the school name and IDs.
2. /api/schools/info
GET. Returns the following for each school.
  * DISE Code 
  * Type
  * Management
  * Category
  * Address
  * Photos
3. /api/schools/dise
GET. Returns all the DISE variables.
3. /api/schools/school/<id>
GET. Return everything in 2 for a particular school.
4. /api/schools/bounds/<bounds>
GET. Return all schools within the bounding box.
5. /api/schools/district/<district_name>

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