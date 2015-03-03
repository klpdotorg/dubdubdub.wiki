This page is to outline the API requirements for the SYS dashboard, as a scratchpad / note-making page, which we can translate to specific tickets after outlining requirements here.

Refer to this ticket for an idea of the front-end this API needs to support: https://github.com/klpdotorg/dubdubdub/issues/445

## End-points required

### Summary end-point:
To provide an over-all summary across all SYS sources -- 
/api/v1/stories/summary

Needs to return:
 - total count of stories
 - total count of schools
 - total count of schools with stories
 - counts of stories per respondent type
 - total counts per source
 - answer counts for questions marked as common across all stories


### Summary per source:
To provide a summary per SYS source --
/api/v1/stories/meta/?source=<source> (not sure this is the best URL / format, just needs to be similar to what we already have here..)

Need to think about this a bit (and edit this page) -- maybe we need different end-points for different sources that return slightly different things.

https://github.com/klpdotorg/dubdubdub/wiki/API-Specification#8-get-apivversionboundaryparliamentid-returns-the-specific-boundary-either-admin1-2-or-3

### 1. GET /api/v:version/stories/boundary/admin1/:id/ the specific boundary (either admin1, 2 or 3, parliament, assembly, ward, pincode).
Query parameters
   * source. Optional ('all','ivrs','community','website'). Default 'all'
   * type. Optional ('all', 'schools', 'preschools'). Default is 'all'.

Response 
   * Count of stories per source
   * Total count of active schools/preschools - not sure if some other API call can get you this already
   * Count of schools/preschools with stories
   * Respondent types and break up

JSON
`{'count_stories': ['school':['ivrs':500,'community':300,'website':200]],'preschool':['ivrs':200,'community':100,'website':50]],`

`'count_total_schools': ['school':1000,'preschool':500],`

`'count_schools_with_stories': ['school':['ivrs':500,'community':300,'website':200]],'preschool':['ivrs':200,'community':100,'website':50]],`

`'respondents':['school':['parents':400,'teachers':300,'community':150,'staff':150], 'preschool':['parents':100,'teachers':100,'community':150,'staff':0]]}`