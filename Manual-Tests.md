# 1. Open landing page
**Preconditions:**
* User is logged-in in JIRA
* Agile Planning Platform plug-in installed
* APP enabled in current Project

**Test Steps:**
*  From top toolbar choose Agile Planning item
*  Select My Planer from the dropdown menu
*  Prove layout of My Planer Page as shown in the screenshot and check that following components are existing:
   * Navigation side bar
   * Tabs bar
   
**Expected Outcome:**
* My Planer item can be selected and opened
* Layout of My Planer is as shown in screenshot
![](https://github.com/emiliakaf/Images/blob/d6e948ec3383de70f4e44d62d0c3077e3fe7d088/User%20Docu/landing_page..PNG)

# 2. Personal Calendar
**Preconditions:**
* User is logged-in in JIRA
* Agile Planning Platform plug-in installed
* APP enabled in current Project
* My Planer landing page has been opened

**Test Steps:**
* Check if layout of calendar is shown properly
* Click on one of the issues, you should be redirected to the detailed view of the request 

**Expected Outcome:**
* Calendar Layout shown as expected
* User has been redirected to issue detailed view after clicking on the issue in the calendar



# 3. Request Overview Tab
**Preconditions:**
* User is logged-in in JIRA
* Agile Planning Platform plug-in installed
* APP enabled in current Project
* My Planer landing page has been opened

**Test Steps:**
* Once in the landing page, click on the last tab called Request Overview
* Check if the layout of the tab is as shown on the screenshot
![](https://github.com/emiliakaf/Images/blob/d54ad76581a7d1a82240f56b016072b51daa6ce9/User%20Docu/requestOverviewTab.PNG)


# 4. Export Requests
To be implemented in long term
# 5. Go to Advanced Search
**Preconditions:**
* User is logged-in in JIRA
* Agile Planning Platform plug-in installed
* APP enabled in current Project
* My Planer landing page has been opened

**Test Steps:**
* Once on the landing page, click on the last tab called Request Overview
* Click on the button Go To Advanced Search

**Expected Result:**
* After clicking the button you will be redirected to the native JIRA search

# 6. List View
To be implemented in long term
# 7. Detail View
To be implemented in long term
# 8. More
To be implemented in long term

# 9. Project
**Preconditions:**
* User is logged-in in JIRA
* Agile Planning Platform plug-in installed
* APP enabled in current Project
* My Planer landing page has been opened

**Test Steps:**
* Once on the landing page, click on the last tab called Request Overview
* Next click on the dropdown menu with the name of the last project opened by the user
* Start typing in another name project

**Expected Outcome:**
* All existing projects should appear in the dropdown
* Desired items should appear while typing into the field

# 10. Type
**Preconditions:**
* User is logged-in in JIRA
* Agile Planning Platform plug-in installed
* APP enabled in current Project
* My Planer landing page has been opened

**Test Steps:**
* Once in the landing page, click on the last tab called Request Overview
* Next click on the dropdown menu called "Type". It should look like this: PLACEHOLDER IMAGE
![](https://github.com/emiliakaf/Images/blob/d54ad76581a7d1a82240f56b016072b51daa6ce9/User%20Docu/requestOverviewTab.PNG)
* Click an item in the dropdown menu. It will be displayed as checked 
* The dropdown button now displays the checked item like this:  "Type: item"
* Clicking multiple dropdown items will display them after "Type:" aswell


# 11. Assignee

**Preconditions:**
* User is logged-in in JIRA
* Agile Planning Platform plug-in installed
* APP enabled in current Project
* My Planer landing page has been opened

**Test Steps:**
* Once in the landing page, click on the last tab called Request Overview
* Next click on the dropdown menu called "Assignee". It should look like this: PLACEHOLDER IMAGE
![](https://github.com/emiliakaf/Images/blob/d54ad76581a7d1a82240f56b016072b51daa6ce9/User%20Docu/requestOverviewTab.PNG)
* Click an item in the dropdown menu. It will be displayed as checked 
* The dropdown button now displays the checked item like this:  "Assignee: item"
* Clicking multiple dropdown items will display them after "Assignee:" aswell

# 12. Status

**Preconditions:**
* User is logged-in in JIRA
* Agile Planning Platform plug-in installed
* APP enabled in current Project
* My Planer landing page has been opened

**Test Steps:**
* Once in the landing page, click on the last tab called Request Overview
* Next click on the dropdown menu called "Status". It should look like this: PLACEHOLDER IMAGE
![](https://github.com/emiliakaf/Images/blob/d54ad76581a7d1a82240f56b016072b51daa6ce9/User%20Docu/requestOverviewTab.PNG)
* Click an item in the dropdown menu. It will be displayed as checked 
* The dropdown button now displays the checked item like this:  "Status: item"
* Clicking multiple dropdown items will display them after "Status:" aswell

# 13. More+ 

**Preconditions:**
* User is logged-in in JIRA
* Agile Planning Platform plug-in installed
* APP enabled in current Project
* My Planer landing page has been opened

**Test Steps:**
* Once on the landing page, click on the last tab called Request Overview
* Next click on the dropdown menu called "More+"
* Click one or more items in the dropdown menu. 

**Expected Outcome:**

* The item in the dropdown menu is displayed as checked
* A new column with the name of the chosen item and respective information for each request in the list is added to the request table
* Clicking multiple dropdown items will display multiple additional columns with respective information presented

# 14. Search

**Preconditions:**
* User is logged-in in JIRA
* Agile Planning Platform plug-in installed
* APP enabled in current Project
* My Planer landing page has been opened
* List View is working correctly

**Test Steps:**
* Once in the landing page, click on the last tab called Request Overview
* Next click on the blue search button. If issues exist, they are displayed in the overview below.
* Click an item in one of the dropdown menus. You can chose one that fits the existing issues for testing.
* Click search and the issues are filtered depending on the chosen dropdown option.

# 15. Switch between JQL and Basic Search
**Preconditions:**
* User is logged-in in JIRA
* Agile Planning Platform plug-in installed
* APP enabled in current Project
* My Planer landing page has been opened
* Request Overview has been opened
* List View is working correctly


**Test Steps:**
* Once in the Request Overview tab, make a query using the buttons (e.g for Status select Open and In Progress, Assignee select unassigned)
* Click the toggle button Use JQL
* switch back to Basic Search


**Expected Outcome:**
* Once you have clicked the button, the query you have built through the buttons will be translated into JQL in the search field (JQL Query of the example above status IN ('Open','In Progress') AND  assignee is Empty )
* you can switch back to basic searchand still your query is saved
![](https://github.com/emiliakaf/Images/blob/9188293d4c1fbdc8bf6e57fa27ee57eb816595b8/User%20Docu/ToggleJQL.PNG)

# 16. Sort Table

**Preconditions:**
* User is logged-in in JIRA
* Agile Planning Platform plug-in installed
* APP enabled in current Project
* My Planer landing page has been opened

**Test Steps:**
* Once on the landing page, click on the last tab called Request Overview
* Next click on header Type/Issue key/Assignee/Reporter/Priority/status and press "Search" to get a list

**Expected Outcome:**
* The sortable columns will re-organize the list in the order of the chosen header. E.g., sorted by Type:
![](https://github.com/amosproj/amos2021ws02-agile-trans-jira/blob/dev/Documentation/sortable%20table.png?raw=true)


# 17. Create Request
**Preconditions:**
* User is logged-in in JIRA
* Agile Planning Platform plug-in installed
* APP enabled in current Project
* My Planer landing page has been opened

**Test Steps:**
1. Click on Create Request in the side navigation on left

**Expected Outcome:**
* If the Request type is not enabled for the current project, a notification is shown.
* If the Request type is enabled for the current project, the user is redirected to the Create issue page where the current project and the request issue type are pre-set.

# 18. Request Overview Button
**Preconditions:**
* User is logged-in in JIRA
* Agile Planning Platform plug-in installed
* APP enabled in current Project
* My Planer landing page has been opened

**Test Steps:**
1. Click on the Request Overview in the side navigation on left

**Expected Outcome**
* User has been redirected to a search view
* Query filters all issues of type Request, which are assigned to the current user.

# 19. Custom Fields
**Preconditions:**
* User is logged-in in JIRA
* Agile Planning Platform plug-in installed
* APP enabled in current Project
* Jira Custom Field Overview has been opened (http://localhost:2990/jira/secure/admin/ViewCustomFields.jspa)

**Test Steps:**
None

**Expected Outcome**

* The following fields are present: Associated Team, Start of Work, End of Work
* The correct types are set (Start of Work, End of Work: datepicker; Associated Team: Single Choice)

# 20. Custom Fields Search
**Preconditions:**
* User is logged-in in JIRA
* Agile Planning Platform plug-in installed
* APP enabled in current Project
* Custom fields are enabled for searching in the settings (read more in README)
* Jira Search Issues view is opened (Search > View all issues)

**Test Steps:**
1. Click +More to add an additional criterion.
2. Choose one or more of the APP custom fields with pre-enabled search (Start of Work/End of Work/Associated Team)

**Expected Outcome**

* The custom fields are present as a criterion
* After selection, the user is able to set a specific value to the field and the issues are sorted in accordance with that value

# 21. General Settings
**Preconditions:**
* User is logged-in in JIRA
* Agile Planning Platform plug-in installed

**Test Steps:**
1. Go to JIRA Administration/Manage apps

**Expected Outcome**

* Agile Planning Platform/_General Settings_ is available and clickable 
![](https://github.com/amosproj/amos2021ws02-agile-trans-jira/blob/dev/Documentation/general_settings.png)


