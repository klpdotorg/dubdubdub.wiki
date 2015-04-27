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

`'boundary' : {'name': XXXX, 'parent':{'district':XXX,'block':XXXX,'cluster':XXXX}}
Parent hashmap may not return for constituencies and case of "All". Also, when it's a preschool the names inside the parent boundary should be Project->Circle`

IMPLEMENTED JSON

`{"ivrs": {"schools": 423, "stories": 1140}, "web": {"schools": 1775, "verified_stories": 2001, "stories": 2008}, "respondents": {"SDMC_MEMBER": 584, "CBO_MEMBER": 539, "PARENTS": 777, "TEACHERS": 94, "VOLUNTEER": 667, "EDUCATED_YOUTH": 666}, "total": {"schools": 20649, "stories": 6478, "schools_with_stories": 2482}, "community": {"schools": 741, "stories": 3330}}`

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

IMPLEMENTED_JSON

`{"ivrs": [{"question": {"display_text": null, "text": "Was the school open?", "key": null}, "answers": {"options": {"1": 1138, "0": 2}, "question_type": "checkbox"}}, {"question": {"display_text": null, "text": "Was the headmaster present?", "key": null}, "answers": {"options": {"1": 999, "0": 141}, "question_type": "checkbox"}}, {"question": {"display_text": null, "text": "Were all the teachers present?", "key": null}, "answers": {"options": {"1": 928, "0": 212}, "question_type": "checkbox"}}, {"question": {"display_text": null, "text": "Were the toilets for children in good condition?", "key": null}, "answers": {"options": {"1": 978, "0": 162}, "question_type": "checkbox"}}, {"question": {"display_text": null, "text": "Were classes being conducted properly?", "key": null}, "answers": {"options": {"1": 993, "0": 147}, "question_type": "checkbox"}}, {"question": {"display_text": null, "text": "Is this a A, B or C grade school based on your observations?", "key": null}, "answers": {"options": {"1": 507, "3": 137, "2": 496}, "question_type": "numeric"}}],`

`"web": [{"question": {"display_text": null, "text": "An All weather (pucca) building", "key": null}, "answers": {"options": {"No": 1, "yes": 41, "Yes": 7, "24": 1, "10": 5, "13": 1, "12": 3, "15": 2, "14": 1, "16": 1, "NO": 26, "40": 1, "1": 3, "3": 6, "2": 7, "5": 3, "4": 7, "6": 3, "YES": 440}, "question_type": "checkbox"}}, {"question": {"display_text": null, "text": "Separate office for Headmaster", "key": null}, "answers": {"options": {"YES": 141, "NO": 325, "Yes": 27, "yes": 39, "No": 17, "Available and functional": 7}, "question_type": "checkbox"}}, {"question": {"display_text": null, "text": "Teaching and Learning material", "key": null}, "answers": {"options": {"on": 1, "yes": 42, "YES": 451, "NO": 15}, "question_type": "checkbox"}}, {"question": {"display_text": null, "text": "Sufficient number of class rooms", "key": null}, "answers": {"options": {"yes": 43, "YES": 229, "NO": 237}, "question_type": "checkbox"}}, {"question": {"display_text": null, "text": "Were at least 50% of the children enrolled present on the day you visited the school?", "key": null}, "answers": {"options": {"yes": 56, "YES": 335, "NO": 131}, "question_type": "radio"}}, {"question": {"display_text": null, "text": "Were all teachers present on the day you visited the school?", "key": null}, "answers": {"options": {"yes": 50, "NO": 248, "YES": 218, "No": 1}, "question_type": "radio"}}],`

`"featured": [], `

`"community": [{"question": {"display_text": null, "text": "Are the teachers regular?", "key": null}, "answers": {"options": {"1": 2774, "0": 344, "Yes": 158, "No": 9}, "question_type": "checkbox"}}, {"question": {"display_text": null, "text": "Do teacher take classes regularly?", "key": null}, "answers": {"options": {"1": 2641, "0": 555, "Yes": 149, "No": 20}, "question_type": "checkbox"}}, {"question": {"display_text": null, "text": "Are the children getting the required academic attenction from the teachers?", "key": null}, "answers": {"options": {"1": 2501, "0": 699, "Yes": 136, "No": 42}, "question_type": "checkbox"}}, {"question": {"display_text": null, "text": "Is there any concern pertaining to the mid day meal?", "key": null}, "answers": {"options": {"1": 2394, "0": 850, "Yes": 151, "No": 25}, "question_type": "checkbox"}}, {"question": {"display_text": null, "text": "Are the SDMC members involved in the progress of the school?", "key": null}, "answers": {"options": {"1": 2322, "0": 829, "Yes": 142, "No": 23}, "question_type": "checkbox"}}, {"question": {"display_text": null, "text": "Does the school have safe drinking water?", "key": null}, "answers": {"options": {"1": 2440, "0": 883, "Yes": 140, "No": 33}, "question_type": "checkbox"}}, {"question": {"display_text": null, "text": "Does school has functioning toiltes for children?", "key": null}, "answers": {"options": {"1": 2231, "0": 972, "Yes": 146, "No": 28}, "question_type": "checkbox"}}, {"question": {"display_text": null, "text": "Does the school has sufficient teacher?", "key": null}, "answers": {"options": {"1": 2240, "0": 851, "Yes": 147, "No": 14}, "question_type": "checkbox"}}]}`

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

IMPLEMENTED_JSON

`{"volumes": {"2040": {"Jan": 0, "Feb": 0, "Mar": 0, "Apr": 0, "May": 0, "Jun": 0, "Jul": 0, "Aug": 1, "Sep": 0, "Oct": 0, "Nov": 0, "Dec": 0}, "2010": {"Jan": 0, "Feb": 0, "Mar": 0, "Apr": 0, "May": 0, "Jun": 156, "Jul": 459, "Aug": 518, "Sep": 171, "Oct": 121, "Nov": 16, "Dec": 0}, "2011": {"Jan": 0, "Feb": 1, "Mar": 0, "Apr": 0, "May": 0, "Jun": 1, "Jul": 3, "Aug": 2, "Sep": 1, "Oct": 0, "Nov": 0, "Dec": 0}, "2012": {"Jan": 0, "Feb": 0, "Mar": 2, "Apr": 16, "May": 0, "Jun": 1, "Jul": 11, "Aug": 1, "Sep": 9, "Oct": 1, "Nov": 7, "Dec": 1}, "2013": {"Jan": 8, "Feb": 5, "Mar": 9, "Apr": 449, "May": 0, "Jun": 2, "Jul": 2, "Aug": 6, "Sep": 34, "Oct": 106, "Nov": 1199, "Dec": 1812}, "2014": {"Jan": 2033, "Feb": 1781, "Mar": 1072, "Apr": 1, "May": 0, "Jun": 225, "Jul": 160, "Aug": 798, "Sep": 2387, "Oct": 3382, "Nov": 2050, "Dec": 2380}, "2015": {"Jan": 695, "Feb": 333, "Mar": 185, "Apr": 11, "May": 0, "Jun": 0, "Jul": 0, "Aug": 0, "Sep": 0, "Oct": 0, "Nov": 0, "Dec": 0}}}`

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

