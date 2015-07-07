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

For requesting 

***
#Data Source Gathering
***
#Unit Testing
***
#Collaboration 