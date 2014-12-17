# Goal 
The goal is to integrate ivrs.klp.org.in as a part of the KLPWWWW application rather than as a standalone application. Currently, it is written in Ruby and the code is here: https://github.com/klpdotorg/ivrs_dashboard

# Specification 
The original specification is below. 

## Client Problem Statement
Akshara Foundation runs an IVRS that their field staff use to collect and record data about schools 
and preschools. Akshara Foundation wants to build a dashboard to visualise this data and explore 
trends. The dashboard will be accessible online and hosted on E2E cloud. The IVRS stores data in 
a database and the data updates on a daily basis. 

## Data Sets
* Data set 1 - School list
* Data set 2 - IVRS Questions 
* Data set 3 - IVRS Response List
See https://www.dropbox.com/s/g6qecjis1b1z6xu/Screenshot%202014-11-25%2018.52.45.png?dl=0

## Assumptions
The hierarchy of schools is Cluster -> Block -> School. The hierarchy of preschools is Circle -> Project -> Preschool. An IVRS survey is considered complete only if more than three or more questions are answered. Incomplete responses should not be shown in dashboard. Each survey has 6 questions.

## Existing Solution
Pykih will write a Ruby on Rails based dashboard. This Rails app will read the data from client’s  database, OLAP model the data in a new database and then expose the data to front-end via APIs.  A nightly cron job will refresh the OLAP model. 

## How does it look?

First Proposed: See https://www.dropbox.com/s/ve50b38capno0xu/Screenshot%202014-11-25%2018.53.08.png?dl=0
Later options: 
* https://www.dropbox.com/s/cfuc3w7lj9m8vrc/klp%20design1.png?dl=0
* https://www.dropbox.com/s/886wtgmecj4qjip/klp%20design2.png?dl=0
* https://www.dropbox.com/s/mhsn9mq0io8ab0m/klp%20design3.png?dl=0
There are two pages. One dedicated to pre-schools and another dedicated to schools. This is needed because the questions, school types and geo-hierarchy are completely different for both.

### Trends of number of responses
Next, we are focusing on number of responses coming in. So we show three things:
* Number of responses arrived yesterday
* Number of responses arrived in last week / month 
* A column chart showing trend of number of responses across month-year
* The column chart is selectable i.e. to get responses from between Mar 2013 to June 2013, simply  drag and select the bars within that date range.

### Geographic Filtering
Next, you have a Karnataka revenue district map showing density of schools. On clicking a district, 
a “breadcrumb” appears that allows user to select cluster and block. (not shown in the mock-up)
School Type, Q1, Q2, Q3, Q4, Q6 become pie charts. Each slice of pie charts are also selectable 
i.e. you can filter your data by saying I want only those responses who selected YES in Q1.
Table: Finally, the answers are listed in a table.

### Interactivity
Each of the elements are inter-connected to allow for visual querying and data discovery i.e.
* District selection through Map
* Month/Year selection through Column Chart
* Answer selection through pie chart
* The school name can be selected via a drop-down. 

## Technology to be used
* HTML, CSS, JS
* Ruby 1.9.2 and Rails 3.2.13
* Crossfilter.js and dc.js / Angular 
* PostGreSQL
* Pentaho Data Integration (may be)
* Cron Job / Delayed Job

# Current Specification

* Need to integrate this app with the main KLP application as it needs to be a part of it and not independent. 
* It also needs to use the KLP APIs to read and write data and store IVRS call data in to the SYS DB.

## Ingredients

Let's look at the elements for this application. 

### IVRS Data
This comes from Mahiti as they host the IVRS application for us. There are two ways to access the data. If you want to get a bulk download of the data for a specified time period, you can use this: http://89.145.83.72/akshara/ but if you want to access it via the API you can do so for a date range like this: http://89.145.83.72/akshara/json_feeds.php?fromdate=11/01/2014&enddate=11/24/2014 or even for a single day like this: http://89.145.83.72/akshara/json_feeds.php?fromdate=06/27/2014&enddate=06/27/2014

### Validating the Data & Error Checking
We also need a way to validate the data [as mentioned in the original specification] and to check for API failure errors etc. So, for example, if the API fails on Day 1, when pulling in data in Day 2, it'd be good to get data for Day 1 too. Maybe we can pull data daily and weekly or something to see if we have missed anything. I assume if the weekly pull fails, we will re-try it or something. 

### Parsing the Data
We then need to look up the KLP IDs, via the KLPWWW API, so we know institution details and types. Once we know that, we know the questions too and the answer for each one. 

### Storing the Data
Ideally, we will store this in the KLPWWW SYS DB. IVRS as a source already exists in https://klp.org.in/admin/stories/source/ We will need to create a new question group for this: https://klp.org.in/admin/stories/questiongroup/ Some of these questions may already exist in https://klp.org.in/admin/stories/question/ but some may need to be created and then we will need to create a new question group questions for IVRS here: https://klp.org.in/admin/stories/questiongroupquestions/

Remember that these will not have a name of a submitter. Just a mobile number. The date/time of the call is the timestamp for the story too. I don't know what implications this has for the API use. 

### Using the Data
Of course, we need to use this data to re-create the dashboard type view that exists. However, since we are storing it in the SYS DB, it'd be nice if these showed up both on the homepage in that Recent Stories/Shared Stories section (albeit with no name and the mobile number shown or we need to create a dummy user for such stories or reuse the Team KLP one) and on the individual SYS pages of each institution. I assume the SYS API will need to be re-done to include this data. Is it possible to show the data source of each SYS too on the SYS page for each school? 

## Approach
1. As part of the dubdubdub stories app, we will write a management command to hit the API and populate the database tables. Note the details - if the API is not responding, fail gracefully. Make sure that the previous data is retained.
2. Extend the [Story API.](https://github.com/klpdotorg/dubdubdub/wiki/API-Specification#share-your-story) to do the following -
  * Get Stories by the type of source - ivrs, web,csv, mobile.
  * Modify [this endpoint](https://github.com/klpdotorg/dubdubdub/wiki/API-Specification#3-get-apivversionstories----return-the-total-number-of-stories-comments-of-each-story-if-available-for-the-school-id) to take the following filters - 
    * source
    * district, block or circle, cluster or project (aggregated.)
  * Add another endpoint to aggregate answers for each questions, with the above filters. Like
    * /api/v1/stories/answers/q:id/

## Final Approach

1. Create a  /stories/meta?source&district&block
returns total responses, array of responses for month
numbers by school type (preschool, school)
counts for every answers for every questions.

2. Modify /stories?source&verified&school&admin1&admin2&admin3
