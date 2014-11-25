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
Data set 1 - School list
Data set 2 - IVRS Questions 
Data set 3 - IVRS Response List

See https://www.dropbox.com/s/g6qecjis1b1z6xu/Screenshot%202014-11-25%2018.52.45.png?dl=0

## Assumptions
The hierarchy of schools is Cluster -> Block -> School. The hierarchy of preschools is Circle -> Project -> Preschool. An IVRS survey is considered complete only if more than three or more questions are answered. Incomplete responses should not be shown in dashboard. Each survey has 6 questions.

## Existing Solution
Pykih will write a Ruby on Rails based dashboard. This Rails app will read the data from client’s  database, OLAP model the data in a new database and then expose the data to front-end via APIs.  A nightly cron job will OLAP model 
www.pykih.com Page 2 of 4 Pykih Data Viz.

## How will it look?

See https://www.dropbox.com/s/ve50b38capno0xu/Screenshot%202014-11-25%2018.53.08.png?dl=0

There are two pages. One dedicated to pre-schools and another dedicated to schools. This is needed because the questions, school types and geo-hierarchy are completely different for both.

### Trends of number of responses

Next, we are focusing on number of responses coming in. So we show three things:
* Number of responses arrived yesterday
* Number of responses arrived in last week / month 
* A column chart showing trend of number of responses across month-year

The column chart is selectable i.e. to get responses from between Mar 2013 to June 2013, simply 
drag and select the bars within that date range.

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
The school name can be selected via a drop-down. 

## Technology to be used
• HTML, CSS, JS
• Ruby 1.9.2 and Rails 3.2.13
• Crossfilter.js and dc.js / Angular 
• PostGreSQL
• Pentaho Data Integration (may be)
• Cron Job / Delayed Job
