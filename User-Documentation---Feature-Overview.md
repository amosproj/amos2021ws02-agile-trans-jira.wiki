This plugin implements a capacity planner which is part of an Agile Planning Platform.

The capacity planner optimizes the coordination between agile teams to make sprints time-efficient.

![](https://github.com/emiliakaf/Images/blob/28102eeb3a8eac55c9a287e4afb33da81a46687b/User%20Docu/Capture.PNG)


## Agile Planning Dropdown

The dropdown in the top bar contains quick links to the general pages for our plugin.

![Dropdown Menu](https://github.com/emiliakaf/Images/blob/19538440b24b99ca92203967b96d5d37c086a29a/User%20Docu/dropdown-menu.PNG)

Through the Agile Planning Menu, the user can access the Capacity Planner and access the Team Management location.

_**My Planner**_: leads the user to the main page of the Capacity Planner

_**Team Management**_: overall management of teams and creation of new ones

## Planner Main Page

The planner main page gives an overview of both personal and team calendar, so that a Team Manager can easily control the available capacities of their team. Once they have an overview of the available capacities, they can switch to the Request Overview Tab in order to get an overview of the existing requests.

### Planner Modes
_**Personal Calendar**_: a calendar view of all not finished requests to which the current user is assigned
![](https://github.com/emiliakaf/Images/blob/fff5201813e098b748e035ef68f43e293ed764a5/User%20Docu/landing_page..PNG)

_**Team Calendar**_: a calendar view of the team requests in progress  - To be implemented

_**Request Overview**_: users can use either a basic or JQL search in order to filter requests relevant for them.

![](https://github.com/emiliakaf/Images/blob/102691ade03e1aa53d93dc000fc4c9bab3569d2d/User%20Docu/request%20overview.PNG)

### Side Navigation

The side navigation gives an overview of the commands specific for the Capacity Planer

![](https://github.com/emiliakaf/Images/blob/a82c3aed715adea96e462fdb594b57c72a53bfd5/User%20Docu/sideNavigation.PNG)

**_Manage Teams_**: Quick link to the Team Management - To be implemented

_**Add Team Members**_: by clicking on it a Team Manager can add new members to teams they are responsible for  - To be implemented

_**Create Request**_: by clicking on it the create panel pops up and the user is able to create new request
![](https://github.com/emiliakaf/Images/blob/a1454f634a21100b91cfd88ea87072704f7535e1/User%20Docu/createIssue.PNG)


**_My Closed Requests_**: leads the user to a preset query, which filters all requests assigned to the current user which are done



## Team Management - To be Implemented
The Team Management gives the system administrator the ability to manage the teams available within the application. It is possible to map a team to a group from the Jira user management. Furthermore, Each Team has a team leader, which is then able to administer the users within this team.

![](https://github.com/amosproj/amos2021ws02-agile-trans-jira/blob/dev/Deliverables/team_mgmnt.png)

## General Settings - Partly Implemented

The general settings allow the administrator to define important settings for the system, including the plug-in.
All of the following settings should be brought under the same location - To be implemented


### Definition of important statuses - To be implemented
In which status a request on this Jira instance should be accepted or declined? When has a request to be decided on? You can set normal Jira states to these questions here

### Plugin relevant issue fields 
Set the start date / end date field of the plugin as well as the field for displaying the different team options.
![](https://github.com/emiliakaf/Images/blob/c98b57e0670b09ec3329d25c09e26ae5db8cbc30/User%20Docu/customFields.PNG)

### Request issue type
A plug-in specific issue type, with which capacity requests to teams are done.
![](https://github.com/emiliakaf/Images/blob/c98b57e0670b09ec3329d25c09e26ae5db8cbc30/User%20Docu/requestType.PNG)

### Correct schemes - To be implemented
In Jira, a request can have a number of fields providing additional info and a specific workflow. In the general settings, you can set the default workflow and the default field scheme. It will be considered, when enabling the plugin to project settings.



## Project settings - To be Implemented
Enable and disable the plugin on specific projects. When enabled, the plugin will show all necessary options for using the plugin on this project. Furthermore, the plugin performs a sanity check, if the correct schemes have been added to the project and offers quick actions to improve configuration errors.

![](https://github.com/amosproj/amos2021ws02-agile-trans-jira/blob/dev/Deliverables/project_settings.png)
