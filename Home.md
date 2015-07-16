#Wiki

#Front End
##Website Layout
###Conceptual Layout 
The layout and design of the website was first conceptually mapped out, and a rough draft version was drawn out on paper. From here, a pre-made bootstrap template was picked based on how well it fit with our desired layout. The template was cut and edited, and pieces of code that were not applicable to the desired website design were deleted, leaving the bare minimum pieces of code that were applicable to our design. From here, the draft design was reviewed, and the remaining non-implemented parts of the design were brought to light.

For phase two, we sat down to figure out the proper way to turn all of our static images into dynamic templates. The only static pages that were left were the index and about pages, leaving the three dynamic table pages, which held the conference table, team table, and player table, as well as the dynamic profile pages for each conference, team, and player. 

###Implementation of Concept
Referencing the Bootstrap pre-made template, a base page model was created that consisted of the custom **"College Football Database"** title, followed by a navigation bar that linked to the three main pages: _Home_, _NCAA FBS_, and _About_. The base model then had a scrolling white block with various text and column options, followed by a white page footer. A grassy field background was created and added to the base model background, to be implemented on every page throughout the site. This base model was used to create each of the subsequent pages needed to complete the layout design.
For phase two, the first thing we did was make the dynamic base.html page that could be used to add in the area that would be considered dynamic in the other pages. The way it worked was to populate the base.html page with all of the Link tags and MetaData tags at the top, as with the default header points needed for any base HTML fiel, then have the code necessary for the page logo title and the navigation bars that would appear on every page, then insert an area to by dynamically populated. Then the base.html page would end with a footer, to be had on every page, and at the very bottom would have the javascript and script retrieval pieces of code. 


###Layout Implementation
The layout of the website begins at the root: the _Home_ page. From here, a navigation bar allows the user to travel to the _NCAA FBS_ and the _About_ pages. An additional navigation bar holds links to _Conferences Table, Teams Table_, and _Players Table_ web pages. From the first navigation bar, The _Home_ page consists of a brief, visually appealing intro to the site, while the _NCAA FBS_ page consists of the list of NCAA FBS Division 1 conferences, with all the teams listed under each conference. Each of these conferences and teams lists are made of links to an individual profile page for the conference and for each of the teams. 

The _Conference Profile_ page holds statistical data about the selected conference, and lists each team in the conference, also with a link to each of the team's profiles. The _Team Profile_ page holds statistical data about the selected team, including the team schedule for the upcoming year and the previous year's team roster. The roster lists links of each of the players on the roster that link to an individual _Player Profile_ page for the selected player. The player profile page shows data about the selected player, including the name, number, photo, height, weight, etc. for the player, and also includes links back to the player's team profile. The final page on the first navigation bar is the _About_ page, which holds information about the website design team: the **Graybeards**. This page gives the team bio and stats, along with a personal bio and the stats for each team member. 

For the second navigation bar, it holds each of the tables, the first page is the _Conferences Table_ page, which has a sortable table holding all of the conferences, along with the relevant sortable data. The next page is the _Teams Table_ page, holding a sortable table holding all of the teams in the NCAA FBS division, along with their relevant sortable data. The final page on this navigation bar is the _Players Table_ page, which holds a sortable table listing all players from all teams, along with their relevant sortable pieces of data. 

As for phase two, using the base.html page, there was a lot of work that went in to changing each piece of static data into a dynamic API call, that would go and retrieve the appropriate information needed to populate the paper with the proper data. Each page had variables associated with it that had to be referenced in order to call the appropriate API call and retrieve that information that was needed.
***
#### 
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

**Dynamic loading for tables**

With the website becoming based on dynamic loading from API calls, the data tables need to be automatically filled in. This is done by a for loop call in the html, such as {{% for team in conf.teamset %}} <print out data to table> {{% endfor %}}. This will go through all teams within that selected conference and be able to print out their attributes to the table, dynamically. This is continued similarly for all the entire tables looping through teams, conferences, and players to display to correct data.

**Updates to table: Responsive**

An addition added was the data tables being responsive to mobile or tablet devices. The tag "div class="table-responsive"" is added above the table as well as to the (document).ready(function()), "responsive" : true, to allow the tables to shrink down and add a bottom scroll bar to fit a larger table on smaller devices. Future projects can update this feature to include FooTables which break down the table for smaller devices to add a drop down feature for each row that includes the broken off data from the large columns.  

**Updates to table: Modals**

On our conference table, the idea of listing out the conference's list of teams on the table didn't make sense, so the idea of a modal came up. This puts a modal button in the table, <button type="button" data-toggle="modal">. This allows the user to click the modal button and the modal body will pop up with the selected conference's teams which are linkable to their pages by attaching the http link with the name of the team by adding {{team.name}} to the href. For more information about modals, reference [bootstrap-examples](http://getbootstrap.com/javascript/) and scroll down to the modal's section.  

**Updates to table: Player table loading issue**

Our player database is very large which causes strain on filling in the data table for over 14,000 college football players. Currently, our player table wants to load in all the players first (which takes a significant amount of time) then apply the data table additions such as the filter search, sorting, and pagination which is not ideal on the client side. Our idea is to allow server-side processing (with Ajax) to only upload our page size of 50 players per pagination page while the server continues to process and upload the rest of the database behind scenes.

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
The UML design utilizes three models that include college football **conferences**, **teams**, and **players**. Ideally, the relationships to each model are designed for a player to only belong to one team and conference, a team to only belong to one conference and possess zero to many players, and a conference to contain zero to many teams and players. These models will be able to be a blueprint to populate the model’s webpage links with the many attributes associated with the model. Additionally to come,there will be a games model to complete the relationship between teams and games to create a 2015 schedule for each team to complete our UML design. This provides the user with an idea of upcoming games they could attend or watch on the television at the designated time.

[See the UML for yourself!](http://cfdb.me/UML.pdf)

###Conferences Model and Data

For the conference model, the attributes are conference _name, year founded, current conference champion, teams in the conference, number of teams_, and _commissioner of the conference_. These attributes' data is scraped from webpages from the backend side.  The team’s attribute will be a table that interacts with the database to extract the correct teams that belong to the conference. Each team in the conference will also have a link to their team model. These attributes are subject to change with further exploration into the backend web data scraping process. Including links to each conference’s social media pages and webpages involving the conference can provide a better way a user can view additional content about the conference. There can also be links to news that will include possible membership changes.

###Team Model and Data

The team model includes the attributes _team name, location, roster, schedule, head coach_, and _conference they belong to_. The team model differs from the conference model by having tables for the _roster_, which will possess links for each player model, and a schedule that will be extracted from a table in the database that contains each game played during the season. There are likely to be modifications to the model to include links to team webpages and social media feeds in the future. These links can allow users to gain more access to the history of a team, and news involving the recruiting process the team is going through. Also, including links to future schedules can provide a unique look into the a program’s future and possible opportunities to buy tickets to upcoming games.

###Player Model and Data

Each player model’s attributes include player name, jersey number, player’s position, team they play for, height, weight_, and _hometown_. In the future, the model _may_ include statistics for each player during the season that will be pulled from the database table that includes each player’s statistics. There are other potential attributes to be added depending on the backend process of pulling more information on the players. Other links like articles that include the player, webpages with information on the player, and social media aspects that are associated with the athlete. This can provide information that represents the impact a player has on their respective team.

###Games Model and Data 

For the games model, the attributes are identified as game id, home team, away team, date, time, and location. These columns in the games entity qualify as an official college football game to be played during the 2015 season. From this model, a table called schedule will be created by the many-to-many relationship between games and teams. Creating this schedule also allows each team model on the webpage to display their upcoming 2015 games.

###Database

The models.py file has been given a total makeover. This model now allows the api handler calls to interact with the database to retrieve the appropriate data that is unique to each model. The database URI is set up with the dialect corresponding to mysql, driver being controlled by pymysql, and finally using the root user with the appropriate password to connect to a local host's port to the database. After the database is officially set up, the fillDB.py file populates the data that has been scraped through the backend process. Inside the backend contains multiple json files by the names of player, team, conf, and games that will be essential to filling the appropriate fields within each model.

_Note on the UML_

At the moment, the UML is a basic overview that will interact with the database to extract the correct data and correspond to the API based off the types of the models and their associated relationships to each model. There are possibilities of adding more models and deleting other models to the UML design to create a better correspondence to the API.

***
##Source Gathering

###Gathering the Info

For the backend side of this project, the Python language was used to write the code to be able to get the data needed to populate the datasets in the website.  A Python library called **BeautifulSoup** was used to make the scraping of the webpages easier. The data for the teams and players was found on two different websites, with team data coming from [cfbdatawarehouse.com](http://cfbdatawarehouse.com) and player data coming from [cfbstats.com](http://www.cfbstats.com). A snippet of code for pulling data from _cfbstats_ taken from stackoverflow.com was used as a basis for grabbing the player data from one player at a time and since all the data that was being scraped was in table form it was relatively easy to get to it. 

The data scraped included: player’s attributes for the specific year of 2014 which included their number, name, position played, year in school, height, weight, hometown, and last school played at. A dictionary was built for all teams and their specific URL unique identifier so that the URL’s could be traversed to grab all the player’s data at one time.  Having the ability to go through all the players specific URL’s enabled the implementation to be able to create a text file with all the players and their stats separated by their team names. 

In addition to the player stats already given, the player’s pictures were scraped from the internet as well.  Not all players had pictures available to scrape so this was only performed for players with pictures.  In the case that they did not have a picture a default picture was given.  The picture data was scraped from cbssports.com for each player that it was available. To do this the first thing done was getting a list of all the teams URL’s.  To achieve this “urllib” and “re” were used to search through the pages and find the necessary info, which in this case was the team name.  Regex was used to fill in the place of all the team names in the URL for unique identifier for each page.  This gave a list of all of the team URL’s for which to search through for the pictures themselves.  Regex was not able to be used for finding the individual pictures as random values were used by cbssports as unique identifiers.  In order to get to the individual pictures for each player, the location of the pictures in the HTML file had to be searched for and then the picture links could be saved.  Once the links to the individual pictures were created, they were parsed into a JSON file in order to be used by the database.
In order to get the team stats, a similar method to what was done for the conference stats was used.  The information was scraped from Wikipedia.com and all the information for the team stats came from there.  In order to get the information, the FBS conference page was used because it included all the information that was needed but without the coach’s name.  All the data from that page that was needed was scraped and was added to the JSON file.  For the coach’s name, the inner page had to be opened and then found on that page.  It opened the Team’s nickname page to then search through HTML to where the coach’s name was included and then the name was pulled out and put into the JSON file as well.  Doing this built the full team stats file to be put into the database.  For the future, some other things to be done are scraping data such as team colors to be used to customize each team’s page. 
 

###Parsing the Info

After getting the text file with all the players and their individual stats, the next step was to get all the teams and their stats.  To be able to navigate through the webpages was different from cfbstats.  The pages URL unique identifier were separated first by the first letter of the team name, then they were separated by the full team name.  To handle this, the index of the first character of the string was assigned to a string which was then placed in as the first unique identifier. For the second part of the unique identifier, the team name from the dictionary was modified to fit the input needed which was without spaces or dashes, and those were replaced by underscores.  After this was implemented all of the team pages were successfully being browsed to and then the only thing left to do was to get the stats that were wanted. To get to the data for the teams was much more tedious for this website because none of the data needed was in table form. The source code for team webpages from [cfbdatawarehouse.com](http://cfbdatawarehouse.com) had to be analyzed to find out where the data was located specifically and in between what tags. Once that was located, _BeautifulSoup_ provided a very elegant way to find the surrounding tags and just pull out the data that was wanted, which was then output into a text file. The data was then converted into JSON files so that the database could easily intake the data.

***
#Unit Testing
For unit testing so far we have tests.py calling the APIs externally. The models.py is running on the web server listening for API calls. tests.py makes the API call and compares the result it gets from the API call with a known good, if they are the same then the test passes. The tests include testing of the player data from the API call of 3 individual players, with 3 different tests performed on each player.  For the conference unit tests, there are 3 separate conferences that have 5 different tests being run on each conference.  Finally there are unit tests for the team data of 3 separate teams, which includes 4 different tests of each team.

There are currently (36) unit tests, (~3) per API function for functions in models.py.

Coverage is being implemented on the unit tests and is currently passing. However, the data being pulled from the API is from static json that is currently being hardcoded into the models.py file.

***
#Collaboration 
Using Slack as a main post and general communication for team. 

Slack domain is [GrayBeards](https://graybeards.slack.com/messages/no_punt_intended/), project channel is no_punt_intended.