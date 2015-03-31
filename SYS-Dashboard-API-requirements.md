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

`{   'total':[{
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
      }] };`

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

`'community':['Teacher Concerns?':['multival',['teacher':['TLM':40,'HM':20]]],
'Parent Concerns?':['multival',['parent':['Infra':40,'HM':20]]],
'Involvement?':['multival',['teacher':['A':40,'B':50,'C':10],'parent':['A':20,'B':60,'C':20]]]] `

`'featured':['q1':['boolean',['staff':['yes':44,'no:56]]],'q2':['multival',['staff':['A':34,'B':31,'C':35]]]]}`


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
`{'Bangalore South':['total schools':800,'num schools':500,'num stories':400,'call volume':2000,'Top concern':['teacher':'TLM','parent':'Teacher Involment','community':'Lack of Infrastructure'],`

`'Bangalore Central':['total schools':800,'num schools':500,'num stories':400,'call volume':2000,'Top concern':['teacher':'TLM','parent':'Teacher Involment','community':'Lack of Infrastructure'],`

`'Bangalore North':['total schools':800,'num schools':500,'num stories':400,'call volume':2000,'Top concern':['teacher':'TLM','parent':'Teacher Involment','community':'Lack of Infrastructure']}`

