<br>
<div align="center"><img src="https://github.com/Chicago/opengrid/blob/master/docs/media/ekdi.png"></div> <br>
<div align="center"><img src="https://github.com/Chicago/opengrid/blob/master/docs/media/coc.png"></div> 
<div align="center"><img src="https://github.com/Chicago/opengrid/blob/master/docs/media/coclogo.jpg"> </div><br><br>
<p align="center"><b>Open Grid 1.0</b></p>
<p align="center"><b>Test Cases</b></p>
<p align="center"><b>Version 1.0</b></p>
<br>
<p align="center"><b>Submitted By:</b></p>
<div align="center"><img src="https://github.com/Chicago/opengrid/blob/master/docs/media/ekdi.png"></div>
<p align="center"><b>May 2015</b></p>

# Table of Contents

* [ACCEPTANCE](#acceptance)

* [REVISION HISTORY](#revision-history)

* [PROJECT OVERVIEW](#project-overview)

 	* [Document Purpose](#document-purpose)

* [SETUP](#setup)

 	* [Test environment and client](#test-environment-and-client)

* [OPENGRID APPLICATION TEST CASES](#opengrid-application-test-cases)

 	* [User Roles](#user-roles)

 	* [Authentication and Authorization](#authentication-and-authorization)

	* [Functional Requirements](#functional-requirements)

 	  * [Login and Logout](#login-and-logout)

 	  * [Session Time-Out](#session-time-out)

 	* [Page Layout](#page-layout)

	* [Quick Search](#quick-search)

	* [Monitor mode of Quick Search](#monitor-mode-of-quick-search)

	* [Advanced Search](#advanced-search)

	* [Table Functions](#table-functions)

	* [Manage saved queries](#manage-saved-queries)

* [ADMINISTRATION “MANAGE” FUNCTION](#administration-manage-function)

	* [User Administration](#user-administration)

	* [Group Administration](#group-administration)
<br>
<br>

## Acceptance

The signatures below indicate that the City of Chicago’s Department of
Innovation and Technology concurs with the test plan described in this
document prepared by Electronic Knowledge Interchange.

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_
\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

Department of Innovation & Technology Date
<br>
<br>
<br>

 
## **Revision History**

<html>
<table>
<tr>
<th>Revision</th>
<th>Date</th>
<th>Author</th>
<th>Notes</th>
</tr>

<tr>
<td>1.0</td> <td></td> <td>Diana Clem<br> Regina Hightower</td><td><li>Initial Version</td></tr>
</table>
</html>

<br>
## Project Overview

<p>The City of Chicago’s Department of Innovation & Technology (DoIT)
developed OpenGrid, an enterprise geographic information system, to
support situational awareness and incident monitoring and response. In
lieu of reviewing numerous and disparate reports, OpenGrid gives key
personnel access to service calls, asset locations, building
information, tweets and other critical information all in one place.</p>

<p>The OpenGrid architecture consists of three primary parts: the user
interface, service layer, and data layer. The user interface is design
to remain unchanged. The service layer is meant to be flexible to any
data source. The data layer will be implemented based on client
specifications. From the application layer, users may then query data by
type, time and distance from a point or within a boundary, and retrieve
real-time or historical data.</p>

### Document Purpose

<p>This document contains test scripts that will walk through the possible
paths the end user is presented with while navigating the application
and the expected results of each action. The document also contains
sample data-set that that can be used to conduct the testing.</p>

<br>
## Setup

<p>Test Cases can be completed by accessing the application in <b>DoIT's</b>
quality assurance environment.</p>

### Test environment and client

<p>These tests have been performed in the QA environment using the Open
Grid client application.</p>

## OpenGrid Application Test Cases

<p>This section specifies the test cases that should be executed in order
to complete Quality Assurance Test of the <b>Open Grid 1.0 (OG1.0)</b>
application.</p>

<p>The <b><u>‘Execution Steps’</u></b> on each <b><u>‘Test Case’</u></b> outline the actions to
be taken to complete the test case. For each execution step, please
confirm that the actual results match the expected results identified in
the <b><u>‘Expected Results’</u></b> column.</p>

### User Roles 

<p>The test cases below cover the user roles identified in requirement 2.1</p>

- Administrator: able to add users to the system, able to remove users
from the system, may access data in real-time.
- Full Access-Real-time: public safety users; may access data in
real-time.
- Full Access-Reporting: public safety users; may accept slight delay in
data freshness.
- Basic Access-Reporting: non-public safety users: may accept slight
delay in data freshness.

## Authentication and Authorization 
##### Functional Requirements

<p>Authentication and Authorization will be modified to meet the security needs of users adapting OpenGrid. Users must gain access to the system by using a unique username and password.</p> 

### Login and Logout
<font color="red"><b>Precondition:</font> User has unique User ID and password.</b>
 
<table>
<tr>
<th>Execution Steps</th>
<th>Expected Results</th>
<th>Actual Result</th>
<th>Comments</th>
</tr>

<tr>
<td><b> 1. Login</b> <br><br> Launch app: https:xxxxxxxxxxxxxxxxxx</td>	

<td>
<p>When the application is initially opened on the browser and no active OpenGrid 1.0 session exists, a login window will be displayed.</p>
<p>Id and password fields should be enterable.</p> 
<p>Login button should appear only after id and password are entered.</p> 
</td> <td></td>	<td></td>
</tr>

<tr>
<td> <b>2. Valid login</b> <br><br> <p>Execute step 1. Use an userid with access to OpenGrid</p>   
<ol type="a"><li>Type in valid userid and password. Select login button.</li></ol></td>
<td><ol type="a"><li>Type in valid userid and password. Login button should appear only after both are entered. Application landing page should appear. Logoff.</li></ol></td> 
<td></td> 
<td>Open Grid uses its own database.</td>
</tr>

<tr>
<td><b>3. Invalid login</b> 
<p>Execute step 1.</p>
<ol type="a"><li>Type in invalid id and select the login button.
<li>Use an invalid id that is on UMS but not on AD. Type in id and password. Select login button.</li><ol></td> <td>
<p>User should get an error message -</p> 
<ol type="a"><li>“The login failed due to invalid username/password.”</li>
<li>“The login failed due to invalid username/password or you do not have permissions to access the system.”</li></ol></td> 
<td></td> <td></td>
 </tr>

<tr>
<td><b>4. Logout</b>
<p>Execute step 2.</p>
<p>Go to Command bar.  Click your name on the right. From dropdown list, select Logout.</p></td> 
<td><ul type="none"><li>Logout should be on dropdown list.</li><br>
<li>Upon execution of Logout, the login screen should display.</li></ul></td> 
<td></td> <td></td>
</tr>
</table>

## Session Time-Out

Functional requirement 2.2.5 as amended in change request.

<b>Session Timeout</b>

<p>After the application has been idle for 15 minutes, the user will be
logged off. The next action on the screen will result in display of
login page with a message indicating that the session has expired.</p>

<font color="red"><b>Precondition:</font> Establish valid login session.</b> 
<html> 
<table>
 <tr>
  <th>Execution Steps</th>
  <th>Expected Results</th>
  <th>Actual Result</th>
 <th>Comments</th>
 </tr>

<tr>
<td> 
<ol type="b"><li>Login and then have 15 minutes of inactivity. Attempt any command on OG 1.0 (The number of minutes is configurable).</li> <br>
<li>Type in invalid id and password.</li><br> 
<li>Login, perform quick search of tweet data “Tweet xxxx” to invoke the monitoring refresh. Have 16 minutes of no keyboard activity.</li>
</ol></td> 

<td>
<ol type="b"><li>Login page should be presented with message: “Your session has timed out. For your security, you were logged off”.</li><br>
<li>Message should be replaced with “The login failed due to invalid username/password.”</li><br>
<li><p>Session should not time-out.</p></li></ol> </td> 
<td></td> <td></td>
</tr>
</table>
</html>

## Page Layout

***Functional Requirements Ref: 2.3.1-2.3.2***

***Page should match Functional Design section 3.1***


![](https://github.com/Chicago/opengrid/blob/master/docs/media/image99.png)

<div align="center"><b>User with Administrative Rights</b></div>

![](https://github.com/Chicago/opengrid/blob/master/docs/media/image98.png)
<div align="center"><b>User without Administrative Rights</b></div>

<html>  
<table>
 <tr>
  <th>Execution Steps <br> Page Element #, Element Name/Description</th>
  <th>Expected Results</th>
  <th>Actual Result</th>
 <th>Comments</th>
 </tr>

<tr>
<td> 
<ol><li>Quick Search box;clicking on the quick hint icon will display a “cheat sheet” with all the available commands and syntax.</td> 

<td>
<ol type="a"><li><p>Should be able to type in quick search box.</p></li>
<li><p>Clicking on hint icon should bring up the “cheat sheet” with available commands. This box should not block the quick search and should remain visible until closed.</p></li></ol></td> 
<td></td> <td></td>
</tr>

<tr>
<td> 2. Command bar</li><br> 
<ol type="a"><li>Click on “Advanced Search” to bring up the search panel.</li> 
<li>Click on “Clear Data” this will clear the map and table view.</li>
<li> Userid with admin rights. Click on “Manage” to bring up the administration screens.</li>
<li> Userid without admin rights. “Manage” should not be on Command bar.</li></ol></td> 

<td><ol type="a"> <li> Side panel should expose with the Advanced Search menu.  Values already on map remain.</li> <br> <li> All values on map and grid are reset.  Monitoring is turned off.</li> <br>
<li> Side panel should expose with Admin screens.</li><br> 
<li> “Manage” button should not be on command bar</li></ol> </td> <td></td> <td></td>
</tr>

<tr>
 <td>3. User panel, displaying the name of the currently logged in user with a drop down arrow to right of the username for logging out.</td> <td>Display as Described. </td> <td></td> <td></td>
 </tr>

<tr>
<td>4. Zoom-in/out controls <img src="https://github.com/Chicago/opengrid/blob/master/docs/media/image34.png">
</td><td>Map should zoom in, zoom out.</td> <td></td><td></td>
</tr>

<tr>
<td>5. Reset Map view <img src="https://github.com/Chicago/opengrid/blob/master/docs/media/rest.png">; <br>Circumference Zoom <img src="https://github.com/Chicago/opengrid/blob/master/docs/media/image38.png">;</td><td>Map should reset to original view.<br> Map should redirect to include all query results.</td> <td></td><td></td>
</tr>

<tr>
<td>6. Zoom specification control <img src="https://github.com/Chicago/opengrid/blob/master/docs/media/image37.png">;<br> 

Full-Screen control <img src="https://github.com/Chicago/opengrid/blob/master/docs/media/image38.png">; <br> <br> Geo-location control <img src="https://github.com/Chicago/opengrid/blob/master/docs/media/image36.png"></td> <td>Map zooms within specific location.<br> Full screen control returns map to full screen mode. <br>Current location is pinned on the map. </td>
<td></td><td></td>
</tr>

<tr>
<td>7. Layer control <img src="https://github.com/Chicago/opengrid/blob/master/docs/media/image39.png">; this will let the user switch between <br>

<ol type="a"><li>Street View.</li> 
<li>Aerial View.</li> 
<li> Display list of available layers.</li></ol></td>

<td><ol type="a"><li>Street View.</li> 
<li> Aerial View.</li> 
<li>Display list of available layers.</li></ol></td> 
<td></td><td></td>
</tr>

<tr>
<td>8. Measurement Tools <br><ol type="a"> <li>Distance between points.</li> <br> <li> Distance around a point.</li> <br><li>Turn off measurement tool by clicking on icon again.</li></ol></td> <td><ol type="a"> <li> Cursor should measure click to click on map.  Measurement in feet, miles, yards, meters, or kilometers.</li> <br><li> Create circle around point in feet, miles, yards, meters, or kilometers.</li><br><li>Clear measurement mode.</li></ol></td><td></td><td></td>
</tr>

<tr>
<td><p>9. Expandable table view panel.</p> <p>Perform any quick search or Chicago Find.</p></td>
<td><p>Bottom panel shows.</p>
<p>Results of data search with displayable fields for each data point.</p></td> 
<td></td> <td></td>
</tr>

<tr>
<td>10. Main map display</td> <td>Default is City of Chicago </td> <td></td> <td></td>
</tr>
</table>
</html>

## Quick Search

*Functional Requirements Ref: 2.12.4, 2.4.1*

> *A Quick Search box can be used to perform common searches that will
> support the following commands/inputs:*

<font color="red"><b>Precondition:</font> Valid Login</b> 
<html>
<table>
 <tr>
  <th>Execution Steps</th>
  <th>Expected Result</th>
  <th>Actual Result</th>
 <th>Comments</th>
 </tr>
<tr> 
<td>
<p>Address</P>

<ol type="a"> <li>Type “50 W. Washington” in quick search</li> 
<li>Type in “50 Washington”</li></td>

<td><ol type="a"> <li>Finds the specified address on map and in grid.</li>
<li>Finds 50 East Washington and in grid.</li></ol></td>
<TD></TD> 
<TD></TD>
</tr>

<tr> 
<td>
<p>Latitude and Longitude</p>
<ol type="a"><li>Type in 41.8270, -87.6423</li> 
<li>Type in 418270, - 87.6423</li></ol></td>

<td><ol type="a"><li>Displays a marker to show location of latitude and longitude entered. Nothing in grid.</li>
<li> No marker on map and in grid.</li></ol></td> 
<TD></TD> <TD></TD>
 </tr>

<tr> 
<td>
<p>Place Name</p>
<ol type="a"><li>Type “Daley Center” </li>
<li>Type “Eiffel Tower”</li></ol></td>
<td><ol type="a"><li>Shows location of Daley Center, 50 W. Washington. Nothing in grid.</li>
<li> Finds all data points for Eiffel Tower and centers the map. Data in grid.</li></ol></td>
<TD></TD> <TD></TD>
</tr>

<tr> 
<td>
<p>Tweet</p>
<ol type="a"><li>Type "tweet"</li>
<li>Type tweet coupon</li></td>
<td><ol type="a"><li>Pulls up all tweets throughout the grid.</li>
<li>Pull up tweets that have key phrase coupon.</li></ol></td>
<TD></TD> <TD></TD>
</tr>

<tr> 
<td>
<p>Weather</p>
<ol type="a"><li>Type “weather 60602”</li>
<li>Type “weather 60611”</li></td>
<td><ol type="a"><li>Displays a point in the middle of the zip code showing weather information. Data also in grid.</li>
<li>Displays a point in the middle of zip code showing weather information. Data also in Grid.</li></ol></td> <TD></TD> <TD></TD>
 </tr>
</table>
</html>


## Monitor mode of Quick Search

<font color="red"><b>Precondition:</font> Valid login to OpenGrid.</b> 
<html>
<table>
 <tr>
  <th>Execution Steps</th>
  <th>Expected Result</th>
  <th>Actual Result</th>
 <th>Comments</th>
 </tr>
<tr> 
<td>
<ol type="b"><li><b>Quick Search auto refresh</b></li>
</ol><ol type="a"> <li>Type in “tweets”. Leave on screen for 35 seconds</li></ol></td>
<td><ol type="a"> <li>After 35 seconds, the screen should refresh the data.</li></ol></td>
<TD></TD> <TD></TD>
 </tr>
</table>
</html>

## Advanced Search
Functional Requirements Ref: 2.4, 2.10, 2.11-2.12 excluding 2.12.4

<font color="red"><b>Precondition:</font> Valid login to OpenGrid.</b>
<html>
<table>
 <tr>
  <th>Execution Steps</th>
  <th>Expected Result</th>
  <th>Actual Result</th>
 <th>Comments</th>
 </tr>

<tr> 
<td>
<p>Existing Queries</p>
<ol type="a"> <li>In the commonly used query drop down select the commonly used query, then click submit.</li>
<li> Load saved query drop down select the saved query, click submit.</li>

<p>Adding data sets and Standard filters</p>

<li>Click on add datasets, select the saved dataset from the list (for ex: twitter). Click submit.</li>
<p>Add a rule or group to your dataset 
<br>Adding a rule gives you the option to query by date, city, screen name or text.</p>

<p>Additional/Geo-spatial filters<br>There are two filters to search by “Within” and “Near”</p>

<li>Select within, the dropdown menu consist of Map Extent, Drawn Extent, Citywide, Zipcode and Ward. Click on Drawn Extent and submit.</li>
<li> Clear Data - select Clear Data button.</li>
<li>Reset on advance search</li>
<li>Modify the color, size and opacity of the points using icons in advanced search.</li></ol></td> 

<td> 
<ol type="a"> <li>The results from the commonly used query should appear.</li>
<li>The results from the saved query should appear.</li>
<li>The results from the dataset should appear on the map.</li>
<li>Map, table and advance search are all reset as if initially logging on.</li>
<li>Map and table do not change. Criteria on advance search panel are removed (as if initial time to Advanced Search).</li>
<li>Attributes should change as specified.</li></ol></td>
<td></td> <td></td>
 </tr>
</table>
</html> 

## Table functions

<font color="red"><b>Precondition:</font> Valid login to OpenGrid.</b>
<p>Complete an Advanced Search with results. At the bottom of the screen pull up the table grid. The table consists of standard columns: Date, Screen Name, Text, City, Latitude and Longitude. To the right there is a search text box and menu bar. The menu bar holds functions for columns, exportation, Graph, Heat Map, Tile Map and refreshing. The Columns icon is interchangeable allows you to setup table columns suitable to the user.  Export function is a dropdown format that gives you the option to export the data from the table into csv, pdf or excel format. The graph icon gives you the ability to place the data into a graph based off screen name or city. The Heat Map gives you a graphical representation of data where the values contained in a matrix are represented as colors. The refresh function allows you to pause, resume or refresh data within the grid. The Tile Map presents an overview of selected data in tile format.</p>

<html>
<table>
<tr>
  <th>Execution Steps</th>
  <th>Expected Result</th>
  <th>Actual Result</th>
 <th>Comments</th>
 </tr>

<tr> 
<td>
<ol type="a"> <li>Click on one of the Rows. Click on another Row</li>
<li>Resort table by clicking on each heading.</li>
<li>Re-sequence the table by moving one of the fields. Move to end of the row.</li>
<li>Resize column</li>
<li>Save query. Clear Data, Load saved query,submit.</li>
<li>Repeat steps b, c and d. Clear Data, Load saved query, submit.</li>


<p>Finally, a query can be saved along with the selected options on how the points are displayed and any customizations performed by the user to the tabular view e.g. column sizes, column arrangement, etc.</p>

<li>Save query name with special characters.Maximize the number of characters.</li>
<li> Save a new one with same name as old one.</li>
<li>Set multiple color attributes and save query, Clear Data and rerun the save query.</li>
 
<td>
<ol type="a"> <li> Selected point should highlight on map. Data bubble should open. On second click, first bubble should close and new one will open.</li>
<li>Table should resort.</li>
<li>Table should move column to end.</li>
<li>Column should resize</li>
<li>Column size, order and sort should be same as when saved.</li>
<li>Column size, order and sort should be same as when last RUN.</li>
<li>Not sure what the the limit is for the name.</li>
<li>Should get error message that this matches existing name with option to overwrite it or supply new name.</li>
<li>Colors should display as set. Map and table will clear with the “clear data”. Running the saved query should result in same results.</li></ol></td>
<td></td> <td></td>
 </tr>
</table>
</html>

## Manage Saved Queries
</p>All previously saved queries are accessible from the Saved Queries
option on the main navigation menu. When this option is selected, a list
of the user’s Saved Queries is displayed where user can delete or rename
the query. The name of the query is an active link that will perform the
search when clicked.</p>

<p>Opening a saved query will invoke the query and used the user options
saved along with the search criteria.</p>

<p>Recently saved queries can also be opened from the Build query tab.
Selecting a specific query from the Load Saved Query dropdown will load
the saved query. At this point the user can choose to submit the query
as-is or update the query definition to add more datasets or change the
query filter and save it as a query under a different name.</p>

<font color="red"><b>Precondition:</font> Valid login to OpenGrid.</b>
<html>
<table>
<tr>
<th>Execution Steps</th>
<th>Expected Result</th>
<th>Actual Result</th>
<th>Comments</th>
 </tr>

<tr> 
<td>
<ol type="#"><li>Click on Advance Search</li>
<li> Create a query and name and save it.</li> <li>Click on “Load saved query”.New saved query should display.</li>
<li>Click on Manage Saved query.</li>
<li>Click on name of query.</li>
<li>Click back to Build Query.</li>
<li> Query details should be loaded.</li>
<li>Run Query</li>
<li>Modify color on dataset tab.</li>
<li>Saved query.</li>
<li>Click on Manage Saved Query</li>
<li>Click on Run button on saved query.</li>
<li>Click on Share button.</li></ol></td>

<td><ol type="#"> <li>Panel displays, default tab is Build Query.</li>
<li>Should get message that query is saved.</li>
<li>Validate new saved query displays.</li>
<li>New page should display all of your saved queries as well as shared queries.</li>
<li>Name should be clickable.</li>
<li>Query should load into build screen.</li>
<li>Same results as original run.</li>
<li>New color should be saved.</li>
<li>Saved over original saved query.</li>
<li>Saved query is on screen.</li>
<li>Results of saved query (new color) should display on map. </li>
<li>Share button will allow user to share with Group.</li></ol></td>
<td></td> <td></td>
</tr>
</table>
</html>

# Administration “Manage” function
    
## User Administration

<font color="red"><b>Precondition:</font> Valid login to OpenGrid. User has been given access as an administrator.</b>
<br>***Functional Requirements Ref: 2.16***

<p>On the application’s administration page, users with Administrator role
should be able to add and remove users from OpenGrid Active Directory
groups. From the Manage pane, when the Manage Users option is selected
from the menu, a user search screen is displayed where users can be
searched by typing in the user name (user ID) or given name (will
require both First and Last Name).</p>

<p>On the User administration screen, the administrator should also be able to:</p>

- Add a new User
- Add a group or groups to a User
- Update an existing User
- Delete A User

<html>
<table>
 <tr>
  <th>Execution Steps</th>
  <th>Expected Results</th>
  <th>Actual Result</th>
 <th>Comments</th>
 </tr>
<tr> 
<td>Select “Manage”
<br>Select “Manage Users”</td>
<td><ol type="a"><li> Should navigate to Manage Users tab</li></ol></td>
<td></td> <td></td>
</tr>

<tr> 
<td>
<p>Select “new user”</p> 
<ol type="a"><li> New Users text box consist of:</li>
<p>User ID</p> 
<p>First Name</p>
<p>Last Name</p>
<p>Groups (Name of Group)</p>
<li>Enter a User ID, Password, First and Last Name</li>
<li>Click on the submit button</li></ol></td>
<td><ol type="a"> <li>New User should appear in the User ID column under Manage Users.</li>
<li>If ID exists in database, it should not let you add the supplicate user id, A message “user id already exists”. If not, you can add the id.</li>
<li>Data should be retained in the new user text box.</li>
<li>New User should appear in the User ID column under Manage Users.</li></ol></td>
<td></td> 
<td>For OpenGrid type in any ID</td>
 </tr>

<tr> 
<td>
<p>Add a group/s to a User</p>
<ol type="a"><li>Select from dropdown list. Select each separately and all of them on different user ids and test functionality by logging on as each user.</li></ol></td>
<td><ol type="a"> <li>Each user id should only have the access granted. Each group can have different dataset access. If a user does not have access to a particular dataset, a message will be returned stating that they do not have access to xx dataset. This occurs for both quick search of data as well as advance search of the data. The dataset will be on the list of available datasets but will return no values and a message.</li></ol></td> <td></td> <td></td>
 </tr>

<tr> 
<td>
<p>Update a User</p>
<p>To the left of the UserID column there is an edit function.</p>
<ol type="a"><li>Click on the small square icon.</li>
<li>Create any updates to the User click the blue submit button.</li></ol>
<ul type="none"><li>Update Password</li>
<li> Update First and Last Name</li>
<li>Click OK</li></ul></td>

<td><ol type="a"> <li>The Update Item text box appears</li><br><li>The updated information should replace the old data.</li></ol>
<ul type="none"><li>The User ID should not be editable.</li><br><li>The Password, First and Last Name can be updated.</li></ul>
<p>The changes should appear in the columns where updates were submitted.</p>
</td>
<TD></TD> <TD></TD>
</tr>


<tr> 
<td>
<p>Delete a User</p> 
<ol type="a"><li>Click on the circle with the (x) in the middle on the first left column before the User ID column.</li>
<li>Click cancel</li>
<li>Click OK</li></ol></td>
<td><ol type="a"> <li>The Manage Users textbox will appear with a question “All queries saved by this user will be deleted as well. Continue?” </li></ol>
<ul type="none"><li><p>If click cancel the User will remain within the list.</li><li>Click OK the User will be removed from the list.</li></ul></p></td>
<td></td> <td></td>
</tr>
</table>
</html>  
                                 

## Group Administration
<font color="red"><b>Precondition:</font>Valid login to OpenGrid. ID has been given access as
an administrator.</b>

***Functional Requirements Ref: 2.18-2.19***

<p>The administrator must be able to create an OpenGrid group and manage a
group’s membership.</p>

<p>On the group administration screen, the administrator should also be
able to:</p>

-  Add a new group
-  Add functions and data types to a group
-  Update an existing group
-  Delete a Group

<html>
<table>
 <tr>
  <th>Execution Steps</th>
  <th>Expected Results</th>
  <th>Actual Result</th>
 <th>Comments</th>
 </tr>
<tr> 
<td>Select “Manage”
<br>Select “Manage Groups”
<ol type="a"><li>Manage Group consist of: <br>Group Details (Group Overview)<br>
Functions (what type of functionality assigned to the Group)</li></ol>
<p>Data Types (The types of datasets)</p>
</td>

<td><ol type="a"><li>Manage drop down should appear. The default screen is the Manage Group Tab.</li></ol></td>
<td></td> <td></td>
</tr>

<tr> 
<td>
<p>Select “new group”</p> 
<p>New Group text box consist of:</p>
<ul type="none"> <li>ID (Userid)</li> 
<li>Name (Name of Group)</li> 
<li>Description (Type of Group)</li>
<li>Enable checkbox</li></ul> 
<ol type="a"><li>Enter ID, Name and Description of new group.</li>
<li>Click on the submit button</li></ol></td>
<td><ol type="a"> <li> New Group textbox appears.</li>
<li>New Group should appear in the Group details column under Manage Groups.</li></ol></td>
<td></td> 
<td></td>
 </tr>

<tr> 
<td>
<p>Add Functions and data types to Groups</p>
<ol type="a"><li>Functions and Data Types columns are both drop down boxes. Functions column consist of app functionality (i.e. Quick Search, Advanced Search)</li>
<li>Data Types consist of datasets within the app (i.e. Twitter, weather)</li></ol>
<p>Select a function and data types based on group column row. By clicking the drop down tab in each column for every group row.</p></td>
<td><ol type="a"> <li>Drop box appears with selection options. </li></ol></td> 
<td></td> <td></td>
</tr>

<tr> 
<td>
<p>Update an Existing Group</p>
<p>To the left of the Group Details column there is the edit function.</p>
<ol type="a"><li>Click on the small square icon.</li>
<li>Create any updates to the Group click the blue submit button.</li></ol>
<ul type="none"><li>Update ID</li>
<li> Update Name</li>
<li>Update Description</li></ul></td>
<td><ol type="a"> <li>The Update Item text box appears.</li><li>The updated information should replace the old data.</li></ol>
<ul type="none"><li>The ID should not be editable.</li></ul><br>
<p>The Name and Description can be updated.</p>
<p>The changes should appear in the group details columns after the updates are submitted.</p>
</td>
<td></td> <td></td>
</tr>

<tr> 
<td>
<p>Delete a Group</p> 
<ol type="a"><li>Click on the circle with the (x) in the middle on the first left column before the Group Details column.</li></ol>
<ul type="none"><li>Click cancel</li>
<li>Click OK</li></ul></td>
<td><ol type="a"> <li>The Manage Users textbox will appear with a question “All queries saved by this user will be deleted as well. Continue?” </li></ol>
<ul type="none"><li><p>If click cancel the User will remain within the list.</li><li>Click OK the User will be removed from the list.</li></ul></p></td>
<td></td> <td></td>
</tr>
</table>
</html> 

<a href="#top">Back to top</a> 