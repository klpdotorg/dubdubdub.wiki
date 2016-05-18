# API Endpoints

API endpoints are broadly classified based on the Entities:
(Note: the URL structure is not very well thought. We can always change it. Unless otherwise noted, all response is JSON.)
We are sticking to how the [Twitter API](https://dev.twitter.com/docs/api/1.1) is and following some pagination aspects of [WorldBank API](http://data.worldbank.org/node/11).

## Surveys

#### 1. GET /api/v:version/surveys/. 
Returns surveys with ID, Name, Status, Partner, Type (School/Preschool), Number of Questions, Created By, Created Date, Last Modified. Paginated.

Status: Implemented.

Note: We don't have Partner, Type, Created By, Created Date, Last Modified

Query parameters
   * format. Optional (CSV, JSON). Default JSON.
   * page. Optional. Default 1.
   * per_page. Optional. Default 50. If 0, fetches all.
   * bbox. Optional.
   * type. Optional. 'all', 'schools', 'preschools'. Default is 'all'.
   * created_before. Optional. date in mm-dd-yyyy
   * partner. Optional. partner=<partner_id>
   * status. Optional. 'all','draft','archived','deployed'. Default is 'all'.
   * created_by. Optional. created_by=<user_id>.

Pagination - specify page number in the response.
Response - `{'page': 1, 'count': 3, 'next': 'url', 'previous': 'url, 'surveys': [surveys]}`

        var data = [
                {
                    "name":"Community Survey",
                    "id": 1, 
                    "partner" :"Akshara Foundation",
                    "createdby":"Megha V",
                    "lastmodified":"05/12/2016 12:00 PM",
                    "createdon":"02/12/2016 12:45 PM",
                    "questions":8,
                    "status":"draft"
                },
                {
                    "name":"Mid-Day Meal Survey",
                    "id": 2, 
                    "partner" :"Akshaya Patra",
                    "createdby":"Megha V",
                    "lastmodified":"02/12/2016 12:45 PM",
                    "createdon":"02/12/2016 12:45 PM",
                    "questions":4,
                    "status":"active"
                },
                {
                    "name":"Infrastructure Survey",
                    "id": 1, 
                    "partner" :"Dept. Of Education",
                    "createdby":"Megha V",
                    "lastmodified":"01/26/2016 5:00 PM",
                    "createdon":"01/26/2016 5:00 PM",
                    "questions":7,
                    "status":"draft"
                }
            ];

#### 2. POST /api/v:version/surveys/

Status: Implemented.

Note: We don't have Partner, Type, Created By, Created Date, Last Modified

Send a JSON with Survey details (Name, Status, Partner, Type-School/Preschool, Created By, Created Date, Last Modified). Return the Survey object.

#### 3. PATCH /api/v:version/surveys/:id/

Status: Implemented.

Note: We don't have Partner, Type, Created By, Created Date, Last Modified

Send a JSON with Survey details all/some modified (Name, Status, Partner, Type-School/Preschool, Last Modified). Return the Survey object. This can be used to "Archive" a survey also. 

              var survey= {
                    "name":"Community Survey",
                    "id": 1, 
                    "partner" :"Akshara Foundation",
                    "createdby":"Megha V",
                    "lastmodified":"05/12/2016 12:00 PM",
                    "createdon":"05/12/2016 12:45 PM",
                    "status":"draft",
                    "end_date":'2016-12-31',
                    "start_date":'2016-06-01', 
                    "questions" : [
                        {"sequence":1, "text":"Does the school have drinking water?","responses":"0,1","type":"radio"},
                        {"sequence":2, "text":"Does the school have Girl's Toilets?","responses":"0,1","type":"radio"},
                        {"sequence":3, "text":"Does the school have Playground?","responses":"0,1","type":"radio"}
            
                    ]
                };

## Questions

#### 1. GET /api/v:version/surveys/:id/questions

Status: Implemented.

Note: We don't have Free Text.

Returns questions by Survey Id with ID, Text, Type (Radio, Checkbox, Free Text, Numeric for rendering), Allowed Values/Range (for Validation)
Query parameters
   * format. Optional (CSV, JSON). Default JSON.

Response - `{'survey_id': 1234, 'questions': [surveys]}`

#### 2. POST /api/v:version/surveys/:id/questions/

Status: Implemented.

Note: We don't have Free Text.

Send a JSON with Question Details - ID, Text, Type (Radio, Checkbox, Free Text, Numeric for rendering), Allowed Values/Range (for Validation). Return the Question object.

#### 3. PATCH /api/v:version/surveys/:id/questions/:id

Status: Implemented.

Note: We don't have Free Text.

Send a JSON with Question Details modified - Text, Type (Radio, Checkbox, Free Text, Numeric for rendering), Allowed Values/Range (for Validation). Return the Question object.

#### 4. DELETE /api/v:version/surveys/:id/questions/:id
Send a JSON with Question ID.

## Users? 

The following list is taken from the dubdubdub API spec.

### 1. POST /user/users : Creates a new user

### 2. GET /user/users : lists users (only for admin)

### 3. GET /user/profile : gets user's own profile

### 4. PATCH /user/profile : edit profile

### 5. POST /user/signin : Login

### 6. POST /user/signout : Logout

### 7. GET /user/resend_verification : Re-send email verification

### 8. GET /user/resend_pin : Re-send SMS PIN

### 9. POST /user/verify_pin : post SMS PIN for verification

## Search

#### 1. GET /api/v:version/surveys/

Status: Implemented.

Note: We will use filter parameters for searching surveys. If it requires complicated search fields, we will override the list() method and implement it on our own.

Send a JSON with (User name, User ID, Survey Name, Survey ID, School ID, Start of survey Entry, Last entry?, Status - Completed/ Partial/Incomplete). This cross references the stories, answers and the User Table
Query parameters
    * start-date and end-date. Optional.
    * boundary. Optional. admin1=<ID>...admin3=<ID>, school=<ID>
    * type. Optional. School/ Preschool
    * userid. Optional.
   
## Stories and Answers 
(These api definitions in further detail are already there and available, somewhere on the wiki, Haris can help update)

#### 1. POST /api/v:version/stories/:school/answers
Send a JSON with question ID and answers. Return the story object.

#### 2 GET /api/v:version/stories/
Return the total number of stories, comments of each story if available for the school ID.
Query parameters
    * source (web, ivrs, csv, mobile). Optional. Default web.
    * start-date and end-date. Optional.
    * version. Optional.
    * boundary. Optional. admin1=<ID>...admin3=<ID>, school=<ID>
    * type. Optional. School/ Preschool
    * verified. Optional. "True", "False","All" Default is "all"

#### 3. GET /api/v:version/stories/verify - Return all the stories that are not verified.

#### 4. POST /api/v:version/stories/:id/verify - Set the story as verified.



