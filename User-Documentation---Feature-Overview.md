This plugin implements a capacity planner which is part of an Agile Planning Platform.

The capacity planner optimizes the coordination between agile teams to make sprints time-efficient.

![](https://github.com/woxihyc/Images/blob/doc/user-pic1.png?raw=true)


## Agile Planning Dropdown

The dropdown in the top Bar contains quick links to the general pages for our plugin.

![Dropdown Menu](https://github.com/emiliakaf/Images/blob/19538440b24b99ca92203967b96d5d37c086a29a/User%20Docu/dropdown-menu.PNG)

through the Agile Planning Menu, the user can access the Capacity Planner and access the Project Settings

_**My Planner**_: leads the user to the planner main page of the Capacity Planner
![My Planner](https://github.com/emiliakaf/Images/blob/898eed0f0f198ea118a0178e6dfa588c2c10a472/User%20Docu/myPlanner.PNG)

_**Team Management**_: overall management of teams and creation of new ones

## Planner Main Page

the planner main page gives an overview of both personal and team calendar, so that a Team Manager can easily control the available capacities of their team. Once they have an overview of the available capacities, they can switch to the Request Overview Tab in order to get an overview of the existing requests.

### Planner Modes
_**Personal Calendar**_: a calendar view of personal issues

_**Team Calendar**_: a calendar view of the requests in progress  - To be implemented

`Mock-up of Calendar`

![](https://github.com/woxihyc/Images/blob/doc/user-pic4.png?raw=true)

_**Request Overview**_: users can use either a basic or JQL search in order to filter requests relevant for them.

![](https://github.com/woxihyc/Images/blob/doc/user-pic5.png?raw=true)

### Side Navigation

The side navigation gives an overview of the commands specific for the Capacity Planer

![](https://github.com/woxihyc/Images/blob/doc/user-pic3.png?raw=true)

**_Manage Teams_**: Quick link to the Team Management - To be implemented

_**Add Team Members**_: by clicking on it a Team Manager can add new members to teams they are responsible for  - To be implemented

_**Create Request**_: by clicking on it the create panel pops up and the user is able to create new request


**_Request Overview_**: leads the user to a preset query, which filters all requests which are open or done


## Team Management - To be Implemented
The Team Management gives the system administrator the ability to manage the teams available within the application. It is possible to map a team to a group from the Jira user management. Furthermore, Each Team has a team leader, which is then able to administer the users within this team.

![](https://github.com/amosproj/amos2021ws02-agile-trans-jira/blob/dev/Deliverables/team_mgmnt.png)

## General Settings - To be Implemented

The general settings allows the administrator to define important boundaries for the system.

### Definition of important statuses:
In which status a request on this Jira instance should be accepted or declined? When has a request to be decided on? You can set normal Jira states to these questions here

### Plugin relevant issue fields
Set the start date / end date field of the plugin as well as the field for displaying the different team options.
### Request issue type
Which issue type should be considered as the request issue type?

### Correct schemes
In Jira, a request can have a number of fields providing additional info and a specific workflow. In the general settings, you can set the default workflow and the default field scheme. It will be considered, when enabling the plugin to project settings.

![](https://github.com/woxihyc/Images/blob/doc/user-pic6.png?raw=true)



![](https://github.com/woxihyc/Images/blob/doc/user-pic7.png?raw=true)



![](https://github.com/woxihyc/Images/blob/doc/user-pic8.png?raw=true)

## Project settings - To be Implemented
Enable and disable the plugin on specific projects. When enabled, the plugin will show all necessary options for using the plugin on this project. Furthermore, the plugin performs a sanity check, if the correct schemes have been added to the project and offers quick actions to improve configuration errors.

![](https://github.com/amosproj/amos2021ws02-agile-trans-jira/blob/dev/Deliverables/project_settings.png)
