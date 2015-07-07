#Wiki


***
#Font End
***
##Layout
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
#Data Source Gathering
***
#Unit Testing
For unit testing so far we have tests.py calling the APIs externally. The models.py is running on the web server listening for API calls. tests.py makes the API call and compares the result it gets from the API call with a known good, if they are the same then the test passes. 

There are currently (9) unit tests, (3) per API function for functions in models.py.

***
#Collaboration 
Using Slack as a main post and general communication for team. 

Slack domain is [GrayBeards](https://graybeards.slack.com/messages/no_punt_intended/), project channel is no_punt_intended.

