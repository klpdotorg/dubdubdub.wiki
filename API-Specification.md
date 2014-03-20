API endpoints are broadly classified based on the Entities:
(Note: the URL structure is not very well thought. We can always change it. Unless otherwise noted, all response is JSON.)
We are sticking to how the [Twitter API](https://dev.twitter.com/docs/api/1.1) is and following some pagination aspects of [WorldBank API](http://data.worldbank.org/node/11).

## Schools
### 1. GET /api/schools/list. Returns 50 school name and IDs. Paginated.
Query parameters
   * format. Optional (CSV, JSON). Default JSON.
   * page. Optional. Default 1.

Pagination - specify page number in the response.

Response - `{'page': 1, 'total': 500, 'schools': [schools]}`

### 2. GET /api/schools/info. Returns following for 50 schools. Paginated.
Query parameters
   * format. Optional (CSV, JSON). Default JSON.
   * page. Optional. Default 1.

Pagination - specify page number in the response.

Response - `{'page': 1, 'total': 500, 'schools': [schools]}`

  * DISE Code 
  * Type
  * Management
  * Category
  * Address
  * Photos

### 3. GET /api/schools/dise/:year. Returns all the DISE variables. Paginated 
Query parameters
   * format. Optional (CSV, JSON). Default JSON.
   * page. Optional. Default 1.

Pagination - specify page number in the response.

### 4. GET /api/schools/school/:id. Return everything in 2 for a particular school.
Query parameters
   * format. Optional (CSV, JSON). Default JSON.

### 5. GET /api/schools/bounds/:bounds. Return everything in 2 for all schools within the bounding box.
Query parameters
   * format. Optional (CSV, JSON). Default JSON.

## Boundary
### 1. GET /api/boundary/districts. Returns all districts.
Response
  * Boundary ID.
  * Boundary Name.

Query parameters
   * format. Optional (CSV, JSON). Default JSON.

### 2. GET /api/boundary/districts/:id/blocks. Returns all blocks in the district.
Response
  * Boundary ID.
  * Boundary Name.

Query parameters
   * format. Optional (CSV, JSON). Default JSON.

### 3. GET /api/boundary/districts/:id/clusters. Returns all clusters in the district.
Response
  * Boundary ID.
  * Boundary Name.

Query parameters
  * format. Optional (CSV, JSON). Default JSON.

### 4. GET /api/boundary/blocks. Returns all blocks.
Response
  * Boundary ID.
  * Boundary Name.

Query parameters
  * format. Optional (CSV, JSON). Default JSON.

### 5. GET /api/boundary/blocks/:id/clusters. Returns all clusters in the block
Response
  * Boundary ID.
  * Boundary Name.

Query parameters
  * format. Optional (CSV, JSON). Default JSON.

### 6. GET /api/boundary/clusters. Returns all clusters.
Response
  * Boundary ID.
  * Boundary Name.

Query parameters
  * format. Optional (CSV, JSON). Default JSON.
 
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