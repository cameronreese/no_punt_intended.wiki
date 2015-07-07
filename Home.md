#Wiki


***
#Front End
***
##Website Layout
***
##Mechanics of the Front End
###DataTables
**Our data tables**

The front end data management is mostly done with a package imported with JS/CSS called dataTables for jQuery. This table along with Bootstrap's help of mobile first front-end framework allows for a very adaptive table. The current website has (6) hardcoded dataTables, (3) that represent the schedules of the (3) model teams, and (3) other tables that represent the conference stats, player stats, and team stats. 

Each of these tables are sortable and searchable because of the dataTable structure which can be seen in the multiple javaScript dataTable files. These files create a table and add in various functions to implement the tables to include the search and sortable features. We followed the references to DataTables from [datatables.net](https://www.datatables.net/) which can be used to modify and add more to the tables. Another reference we followed is from [Bootstrap](https://www.getbootstrap.com/) which can be useful to add additional front end design preferences to html.

**Where they are and how we set them up**

All of the html files that are within the site can be found in our [GitHub](https://github.com/cameronreese/no_punt_intended/tree/master/dataTables/data-tables-bootstrap-3). This folder also includes the css files for both bootstrap and dataTables, images for the ascending and descending images for the tables, and js files for jquery, bootstrap, and dataTables. 

The tables themselves include the schedules of various teams (purdue_schedule, clemson_schedule, and ut_schedule) and the various model tables (conferenceTable, teamTable, and playerTable). All of these tables are initialized by the call $(‘#nameOfTable’).DataTable(). The additional calls within DataTable are ({ "sDom": "<'row'<'col-xs-6'T><'col-xs-6'f>r>t<'row'<'col-xs-6'i><'col-xs-6'p>>",  and  “sPaginationType": "bootstrap" }); which allow for the search, sort ability, and pagination of the table. A side note is that these tables are inside a container as a class with the additional bootstrap modifications such as table-striped and table-bordered as usual. Right now all info is statically generated. In the future it will be dynamically generated.

**Future Intentions for these tables**

A next step for this project is to include links from within the table, such as the player’s schedule and team roster, which would return to the player’s team schedule for the viewer to see when the player will play. This will be done by including a link in the html code within the table that will link to the appropriate table similarly to the front end design of linking pages together. The issue will come with knowing the appropriate team roster or schedule to link to which most likely could be done by reading in the key value’s id of the player, such as Key:{Nick Jordan} teamValue:{University of Texas}. Then the link can take the viewer to the correct team roster or schedule. 

***
##Bootstrap

***
#Back End
##Hosting
Openstack on Rackspace is where the site is being hosted. Using Apache2 web server as the web server. All the website files and API files reside on this server.

`    ip address: 104.239.228.32    `

Pretty URL is:

`   http://cfdb.me   `

***
###API using Flask and Python
* Important Files
    * models.py: contains the API definitions and temporary static json data
    * tests.py: contains the unit tests for the API calls; it does not test models.py directly but makes an actual API call to the server

Flask and python are being used to create a framework for APIs. We are implementing our own framework for calling data from a database and returning a json object. So far the API calls are only GET methods. The entry point to all the calls are as follows:

`    http://cfdb.me:5000/punt/    `

There is no database currently created. Right now there is only static json that we are using to test the API calls and for the unit tests. 

There are currently (3) APIs implemented. One for getting each model type of data. The API paths work as such:

For each model there is a GET api call which you can call by asking for an individual instance of the model type. Alternately you can request for all of the instances of a model type by requesting using a certain keyword.

The API hands you back the data requested in as a json object.

Template for calling a player:

`http://cfdb.me:5000/punt/players/<string:player_name>`

For player_name you need to enter their first and last name using '%20' in place of any spaces.

To retrieve all players, you use "players" as the player_name.

Template for calling a team:

`http://cfdb.me:5000/punt/teams/<string:team_name>`

To retrieve all teams, you use "teams" as the team_name.

Template for calling a conference:

`http://cfdb.me:5000/punt/conf/<string:conf_name>`

To retrieve all conferences, you use "conf" as the conf_name.

For further API details and call tests, you can go to our [Apiary doc](http://docs.punt.apiary.io/#)

***
#Data, Models, and more Data
##Models
###UML
The UML design utilizes three models that include college football **conferences**, **teams**, and **players**. Ideally, the relationships to each model are designed for a player to only belong to one team and conference, a team to only belong to one conference and possess zero to many players, and a conference to contain zero to many teams and players. These models will be able to be a blueprint to populate the model’s webpage links with the many attributes associated with the model.

![](http://cfdb.me/UML.pdf)

***
##Source Gathering
***
#Unit Testing
For unit testing so far we have tests.py calling the APIs externally. The models.py is running on the web server listening for API calls. tests.py makes the API call and compares the result it gets from the API call with a known good, if they are the same then the test passes. 

There are currently (9) unit tests, (3) per API function for functions in models.py.

***
#Collaboration 
Using Slack as a main post and general communication for team. 

Slack domain is [GrayBeards](https://graybeards.slack.com/messages/no_punt_intended/), project channel is no_punt_intended.