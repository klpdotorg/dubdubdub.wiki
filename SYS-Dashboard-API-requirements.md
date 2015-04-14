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

### 1. GET /api/v:version/stories/ 
Query parameters
   * boundary. 'admin1=id'/'parliament=id'/'pincode=value'/'school=id'
   * source. Optional ('all','ivrs','community','website'). Default is 'all'.
   * type. Optional ('schools', 'preschools'). Default is 'schools'.
   * start date
   * end date

Response 
   * Count of stories per source
   * Total count of active schools/preschools - not sure if some other API call can get you this already
   * Count of schools/preschools with stories
   * Respondent types and break up

JSON

`{'school':{   'total':[{
        'label': 'Schools',
        'count': 1000 
      },{
        'label': 'Schools with Stories',
        'count': 800
      },{
        'label': 'Stories',
        'count': 3000
      }],
     'ivrs':[{
        'label': 'Schools',
        'count': 1000
      },{
        'label': 'Schools with Stories',
        'count': 800
      },{
        'label': 'Calls received',
        'count': 3000
      },{
        'label': 'Academic Year',
        'count': '2015-2016'
      }],
      'survey':[{
        'label': 'Schools',
        'count': 1000
      },{
        'label': 'Schools with Stories',
        'count': 800
      },{
        'label': 'Stories',
        'count': 3000
      },{
        'label': 'Academic Year',
        'count': '2015-2016'
      }],
      'web':[{
        'label': 'Schools',
        'count': 1000
      },{
        'label': 'Schools with Stories',
        'count': 800
      },{
        'label': 'Verified Stories',
        'count': 3000
      },{
        'label': 'Academic Year',
        'count': '2015-2016'
      }] },
preschool':{   'total':[{
        'label': 'Preschools',
        'count': 1000 
      },{
        'label': 'Preschools with Stories',
        'count': 800
      },{
        'label': 'Stories',
        'count': 3000
      }],
     'ivrs':[{
        'label': 'Preschools',
        'count': 1000
      },{
        'label': 'Preschools with Stories',
        'count': 800
      },{
        'label': 'Calls received',
        'count': 3000
      },{
        'label': 'Academic Year',
        'count': '2015-2016'
      }],
      'survey':[{
        'label': 'Preschools',
        'count': 1000
      },{
        'label': 'Preschools with Stories',
        'count': 800
      },{
        'label': 'Stories',
        'count': 3000
      },{
        'label': 'Academic Year',
        'count': '2015-2016'
      }],
      'web':[{
        'label': 'Preschools',
        'count': 1000
      },{
        'label': 'Preschools with Stories',
        'count': 800
      },{
        'label': 'Verified Stories',
        'count': 3000
      },{
        'label': 'Academic Year',
        'count': '2015-2016'
      }] }};`

`'respondents':{'school':{'parents':400,'teachers':300,'community':150,'staff':150}, 
                'preschool':{'parents':100,'teachers':100,'community':150,'staff':0}}`

### 2. GET /api/v:version/stories/details/
Query parameters
   * boundary. 'admin1=id'/'parliament=id'/'pincode=value'/'school=id'
   * source. Optional ('all','ivrs','community','website'). Default is 'all'.
   * type. Optional ('schools', 'preschools'). Default is 'schools'.
   * start date
   * end date

Response 
   * Aggregated answer response
   * Question
   * Question_type - boolean/multival/descriptive
   * Respondant - staff/parent/community/teacher

JSON

`{'featured':[{
        'question': 'IVRS: How many schools had all teachers present on the Day of Visit?',
        'score': 440,
        'total': 1000,
        'percent': 44
      },{
        'question': 'IVRS: How many schools had classes being conducted?',
        'score': 260,
        'total': 1000,
        'percent': 26
      },{
        'question': 'Surveys: How many schools had functional toilets?',
        'score': 300,
        'total': 1000,
        'percent': 30
      },{
        'question': 'Surveys: How many schools had drinking water?',
        'score': 440,
        'total': 1000,
        'percent': 44
      }],`

`'ivrs': {'questions':{
        'question': 'How many schools were open on the day of visit?',
        'score': 440,
        'total': 1000,
        'percent': 44
      },{
        'question': 'In how many schools was the Headmaster present?',
        'score': 260,
        'total': 1000,
        'percent': 26
      },{
        'question': 'In how many schools were the toilets in good condition?',
        'score': 300,
        'total': 1000,
        'percent': 30
    },'grades':[{
        'value': 'A',
        'score': 440,
        'total': 1000,
        'percent': 44,
        'color':'green-leaf'
      },{
        'value': 'B',
        'score': 260,
        'total': 1000,
        'percent': 26,
        'color':'orange-mild'
      },{
        'value': 'C',
        'score': 300,
        'total': 1000,
        'percent': 30,
        'color':'pink-salmon'
    },`

`'community': [{
        'question': 'How many schools are the teachers regular?',
        'score': 440,
        'total': 1000,
        'percent': 44
      },{
        'question': 'How many schools have sufficient teachers?',
        'score': 260,
        'total': 1000,
        'percent': 26
      },{
        'question': 'In how many schools are teachers taking classes regularly?',
        'score': 300,
        'total': 1000,
        'percent': 30
      },{
        'question': 'How many schools have children getting academic attenction?',
        'score': 440,
        'total': 1000,
        'percent': 44
      },{
        'question': 'In how many schools are SDMC members involved?',
        'score': 260,
        'total': 1000,
        'percent': 26
      },{
        'question': 'In how many schools are there no concerns about Mid-day Meals?',
        'score': 300,
        'total': 1000,
        'percent': 30
    }] `

`'web':{'questions':[{
        'question': 'Where there was evidence of a Mid-day meal served:',
        'score': 440,
        'total': 1000,
        'percent': 44
      },{
        'question': 'Where 50% of children enrolled in the school were present:',
        'score': 260,
        'total': 1000,
        'percent': 26
      },{
        'question': 'Where all the teachers for all classes were present:',
        'score': 300,
        'total': 1000,
        'percent': 30
      }],
      'facilities':[{
        'facility': 'All weather pucca building',
        'icon': ['fa fa-university'],
        'percent': 44
      },{
        'facility': 'Playground',
        'icon': ['fa fa-futbol-o'],
        'percent': 45
      },{
        'facility': 'Drinking Water',
        'icon': ['fa  fa-tint'],
        'percent': 54
       },{
        'facility': 'Library',
        'icon': ['fa fa-book'],
        'percent': 64
      },{
        'facility': 'Toilets',
        'icon': ['fa fa-male','fa fa-female'],
        'percent': 74
      },{
        'facility': 'Secure Boundary Wall',
        'icon': ['fa fa-circle-o-notch'],
        'percent': 34
      }]`


### 3. GET /api/v:version/stories/volume/
Query Parameters
   * boundary. 'admin1=id'/'parliament=id'/'pincode=value'/'school=id'
   * type. Optional ('schools', 'preschools'). Default is 'schools'.
   * start date
   * end date

Response 
   * Volume by month

JSON
`{'volumes':['Jan':200,'Feb:300,'Mar':400...]}`

### 4. GET /api/v:version/stories/comparison/
Depends on GET /api/v:version/boundary/neighbours

--- On hold

Query Parameters
   * boundary. 'admin1=id'/'parliament=id'/'pincode=value'/'school=id'
   * type. Optional ('schools', 'preschools'). Default is 'schools'.
   * start date
   * end date

Response 
   * Neighbours - Names and ID
   * Aggregated Answers

JSON
 `neighbours = [{
        'name': 'Bangalore North',
        'schools': 1000,
        'stories': 440,
        'needs_volunteer': 'Playground',
        'needs_community': 'Playground',
        'ivrs': 500
      },{
        'name': 'Bangalore South',
        'schools': 1000,
        'stories': 540,
        'needs_volunteer': 'Drinking Water',
        'needs_community': 'Mid-day Meals',
        'ivrs': 600
      },{
        'name': 'Bangalore Central',
        'schools': 1000,
        'stories': 640,
        'needs_volunteer': 'Drinking Water',
        'needs_community': 'Playground',
        'ivrs': 600
      },{
        'name': 'Bangalore Rural',
        'schools': 1000,
        'stories': 740,
        'needs_volunteer': 'Playground',
        'needs_community': 'Mid-day Meals',
        'ivrs': 600
      }];`

