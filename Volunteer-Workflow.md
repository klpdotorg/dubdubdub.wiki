### Step 1
![](https://www.evernote.com/shard/s287/sh/0aff9006-f8cb-4cb7-84ed-311082212428/bbc2687671a2532777f4a6431b491ff4/res/19350f31-319d-41a2-ad64-5469784ae74b/skitch.png?resizeSmall&width=832)

Stuff to do - 
  * Select the location and date.
  * Location could be a **Neighborhood** or a **School**.
  * The calendar will show availability based on the location.
  * **FIXME:** Move location to the top and refresh the calendar based on it.

### Step 2
![](https://www.evernote.com/shard/s287/sh/f423310f-2cf8-419b-b218-1fd63fee3d61/fe53e6c973fbc11c412be3b811db0de9/res/72d890de-eb13-47b2-9845-59d972507e28/skitch.png?resizeSmall&width=832)
  
  * Activities are categorised based on the **Type** of the event AND the **Partner**
    * Type could be one of - Teaching Based, Activity Based, Skill Based.
  * Select the type of activity.
  * Must be able to filter by Partner or Activity Type.

### Step 2.1

### Step 3
![](https://www.evernote.com/shard/s287/sh/bd99e092-ed58-4831-8afe-613f20e4d412/69ce2a276dc4f492ba1c78da5e469f18/res/6a5acf7c-8da8-42db-9fb5-a1a4dff0f72b/skitch.png?resizeSmall&width=832)
* Check login. If logged in, fill up the details.
* Have a small button/link saying 'Login' at the bottom. When clicked, show the login form.
* For sign-up, show the form with email and send them an email to confirm. This is a simple account creation process.

### Step 4
![](https://www.evernote.com/shard/s287/sh/88ad2f72-a453-48e3-8799-89413aaab0d9/f99925aa4fab3122f7a3be4903868fd1/res/4d21b106-94e1-4d8d-9a7d-ef25aa0a915a/skitch.png?resizeSmall&width=832)
* Done and done.

## CHANGES

#### Step 1.
 * Click on the 'Volunteer Now' button on the Volunteer page. 
 * Shows the modal with the location and date picker. Modal picks up location from the user or search box.
 * Show the selection for Activity Type AND Partner. Click Next.
 * It takes you to the Map page with the Volunteer filter in the left pane (revise based on real estate). Populated based on the filters from previous Modal. 
 
#### Step 2.
 * The user plays around with the Volunteer filter. The map will continue to refresh the points based on the filters applied. (Like Foursquare or Airbnb).
 * The filter will include the following - A date picker, Activity Type, Partner and Location search bar.

#### Step 3.
 * The user clicks on a school marker, clicks on the  'Volunteer Here' button. 
 * This will popup the Sign-up Modal. 
 * Indicate the details about the applied filter - Show selected date, activity type and partner
![](https://www.evernote.com/shard/s287/sh/bd99e092-ed58-4831-8afe-613f20e4d412/69ce2a276dc4f492ba1c78da5e469f18/res/6a5acf7c-8da8-42db-9fb5-a1a4dff0f72b/skitch.png?resizeSmall&width=832)
 * Check login. If logged in, fill up the details.
 * Have a small button/link saying 'Login' at the bottom. When clicked, show the login form.
 * For sign-up, show the form with email and send them an email to confirm. This is a simple account creation process.

#### Difference between Volunteer Workflow and Direct Click on a School
 * When using the workflow, since filters are already applied, you will only show the schools that fit the filter selected. 
* When a user clicks the "Volunteer Now" button on a school marker with a filter set, we only show the volunteer activity that fits the chosen filter. The "Volunteer Here" button will inherit the choices made in the filter and show them to the user. All a user will do is to login/fill details. 
* If the user is generally panning around the map and clicks the "Volunteer Here" button, you will show all activities at the school and they will need to go through the workflow to choose one. 
