API endpoints are broadly classified based on the Entities:
(Note: the URL structure is not very well thought. We can always change it. Unless otherwise noted, all response is JSON.)
We are sticking to how the [Twitter API](https://dev.twitter.com/docs/api/1.1) is and following some pagination aspects of [WorldBank API](http://data.worldbank.org/node/11).

## Schools
### 1. GET /api/schools/list. Returns 50 school name and IDs. Paginated.
Query parameters
   * format. Optional (CSV, GeoJSON). Default GeoJSON.
   * page. Optional. Default 1.
   * bbox. Optional.

Pagination - specify page number in the response.

Response - `{'page': 1, 'total': 500, 'schools': [schools]}`

### 2. GET /api/schools/info. Returns following for 50 schools. Paginated.
Query parameters
   * format. Optional (CSV, GeoJSON). Default GeoJSON.
   * page. Optional. Default 1.
   * bbox. Optional

Pagination - specify page number in the response.

Response - `{'page': 1, 'total': 500, 'schools': [schools]}`

  * KLP ID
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
   * bbox. Optional

Pagination - specify page number in the response.

### 4. GET /api/schools/school/:id. Return everything in 2 for a particular school.
Query parameters
   * format. Optional (CSV, JSON). Default JSON.

~~ ### 5. GET /api/schools/bounds/:bounds. Return everything in 2 for all schools within the bounding box. ~~
~~ Query parameters ~~
~~   * format. Optional (CSV, GeoJSON). Default GeoJSON. ~~

## Boundary
### 1. GET /api/boundary/districts. Returns all districts.
Response
  * Boundary ID.
  * Boundary Name.

Query parameters
   * format. Optional (CSV, GeoJSON). Default GeoJSON.

### 2. GET /api/boundary/districts/:id/blocks. Returns all blocks in the district.
Response
  * Boundary ID.
  * Boundary Name.

Query parameters
   * format. Optional (CSV, GeoJSON). Default GeoJSON.

### 3. GET /api/boundary/districts/:id/clusters. Returns all clusters in the district.
Response
  * Boundary ID.
  * Boundary Name.

Query parameters
  * format. Optional (CSV, GeoJSON). Default GeoJSON.

### 4. GET /api/boundary/blocks. Returns all blocks.
Response
  * Boundary ID.
  * Boundary Name.

Query parameters
  * format. Optional (CSV, GeoJSON). Default GeoJSON.

### 5. GET /api/boundary/blocks/:id/clusters. Returns all clusters in the block
Response
  * Boundary ID.
  * Boundary Name.

Query parameters
  * format. Optional (CSV, GeoJSON). Default GeoJSON.

### 6. GET /api/boundary/clusters. Returns all clusters.
Response
  * Boundary ID.
  * Boundary Name.

Query parameters
  * format. Optional (CSV, GeoJSON). Default GeoJSON.
 
## Geo.
Query parameters
  * geometry. Optional (yes, no). Default no. Specifies if the geometry (point, line, polygon) should be returned.
  * format. Optional (CSV, GeoJSON). If geometry=yes, return GeoJSON. Default JSON.

### 1. GET /api/geo/district/:school_id - Returns the district where school belongs.
### 2. GET /api/geo/block/:school_id - Returns the block where school belong. 
### 3. GET /api/geo/cluster/:school_id - Returns the cluster where school belong. 
### 4. GET /api/geo/pin/:school_id - Returns the pincode where school belong. 
### 5. GET /api/geo/mp/:school_id - Returns the MP constituency.
### 6. GET /api/geo/mla/:school_id - Returns the MLA constituency.

## Students

## Teachers

## Programmes

## Assessments

## Share Your Story

## Users.
1. New users
2. Profiles
3. Login, Logout.

## Reports.
1. Fetch reports based on hierarchy

## Assessments
1. 