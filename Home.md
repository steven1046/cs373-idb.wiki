# **Banana-Fish: A Video Game Database**
***

##**Group Members**
* Ruben Baeza
* Nico Vasquez
* Alexander Ventura
* Steven Zvonek


##**Introduction**
   BananaFish is a Gaming database used to find relevant information pertaining to the gaming industry. It focuses on three pillars: games, companies that create games, and jobs in the gaming industry. All of these pillars relate to each other in some way.


##**Problem** 
There are many websites on the web that offer reviews about games and give relevant information about new releases, genres, platforms. The problem is that they don’t show openings for jobs in the gaming industry and allow you to sort the games by company.

##**Solution** 
Our goal is to create a friendly user experience for gamers that allows them to navigate through game titles, read reviews on the games they like, and have an opportunity to connect with the companies that make these games and apply for a job there. We give the users a simple web design so that they can parse through information that links to other information in a tightly connected graph. For instance, the user may see a game they like called World of Warcraft and see that the game is made by Blizzard Entertainment. If they click on this video game developer, they will be taken to their company page where they can find relevant information on where they are located and what games they produce. If they are still interested they may choose to click on jobs openings and apply to become a software engineer or a graphic designer. Users will also be able to browse the job opening pillar and if they see a job opening they are interested in, they can find useful information about the company and the games they produce before they apply so they can know what to expect in the interview.

##**Design**

###Technologies
Multiple technologies were used to build BananaFish, many of them being new to most of the developers involved. It was a good learning experience for us that didn’t know what some of the technologies were.

###Back-end
BananaFish is hosted on a Rackspace virtual machine on an Ubuntu Operating System. We used PostgreSQL as our database, and used Flask models to represent the three pillars.

###Front-end
The BananaFish website is written using HTML, while also using Twitter Bootstrap and AngularJS to style the website to have a consistent theme across each pillar. The website is organized into three pillars: individual games, game companies, and jobs with those companies.


##**RESTful API**
We provide an API for our database so that we and others can have an easy way to access and update information on our server. For each of the entities: Game, Platform, Company, Genre, and Jobs, we provide an API to create an entry using the POST HTTP protocol. We also provide get and get all using the GET HTTP protocol. Using the GET call, one can obtain all the information about one entry for an entity or they can obtain all of the entries for an entity.

##**Game API calls**
* Lookup a Game (GET HTTP request)
Get the game name, image, original release date, deck(a shortened summary), a full description, company id, and game id using game id as the required number parameter.

* Add a Game (POST HTTP request)
Add a game to the database using the game name, game release date, game deck, game description, the company that created it, and the company id using required integer as a parameter. It returns a response with everything and the game id it creates.

* Get a list of all the Games (GET HTTP request)
Returns a json response containing a dictionary containing other dictionaries for each game with attributes being the same as looking up a single game.

##**Company API calls**
* Lookup a Company (GET HTTP request)
Returns a response with the company id, name, deck, description, image/logo, address, city, state, country, phone number, data founded, and website url using a required number parameter. 

* Add a Company (POST HTTP request) 
Add a company to the database using the company name, deck, description, image/logo, address, city, state, country, phone number, data founded, and website url with a new company id number being the required number parameter.  It returns json along with a company id.

* Get a list of all Companies (GET HTTP request) 
Returns a JSON dictionary containing a dictionary for each company containing the company id, name, deck, description, company image/logo, address, city, state, country, phone number, data founded, and website url. 

##Job API calls
* Lookup a Job (GET HTTP request)
Returns a response with required number parameter of job id and company id to get the result of a company id, name, job id, position, description, location, and source url.

* Add a Job (POST HTTP request) 
Add a job to the database with a parameter of a company id and a job id while requesting company id, name, job position, description, location and url.  Returns json along with other job ids.

* Get a list of all Jobs (GET HTTP request)
Returns a json dictionary containing a dictionary for each job with the company id, name, job id, position, description, location and source url.


##**Documentation**

The documentation for BananaFish API: http://docs.bananafish1.apiary.io/#

##**Models**
Our models are Company, Game, Job, Game_Genre, Game_Platform, Genre, and Platform. These models allow easy access to the tables’ data without having to worry about writing the most efficient sql queries ourselves. 

###Company:
This model contains basic information about a company. It has a one-to-many relationship with the Game model as well as the Job Model. Companies are uniquely identified by a company_id.
Job: This model contains information about jobs for a company and has a many-to-one relationship with the Company model.

###Game: 
This model contains information about video games. It has a many-to-one relationship with the Company model, as well as a one-to-many relationship with the Game_Genre and Game_Platform models. Each game is uniquely identified by a game_id.

###Game_Genre: 
This model simply contains game_id - genre_id pairs. It has a many-to-one relationship with the Game and Genre models. Having this model along with the Genre model, which contains the genre’s name, reduces the space required for genre information, as well as allows us to alter a specific genre by editing only one row in the Genre model.

###Genre: 
This model contains a genre_id and the genre’s name. Having this enum model allows us to save time when editing genres, as well as space required for all genre information.

###Game_Platform: 
This is identical to the Game_Platform model except that it links games to platforms. It contains pairs of game_id’s and platform_ids. It provides the same benefits as the Game_Genre model.

###Platform: 
This model contains information about a platform. Having this enum model allows us to save time when editing platforms, if needed, as well as space required for all platform information.

##UML Diagram

![](https://github.com/steven1046/cs373-idb/blob/master/uml.PNG)

##Tests
Testing of the SQLAlchemy models uses a sqlite database. These tests confirm the desired behavior when creating new instances of the different models under varying conditions. Before each test the setup method is called. This creates a fresh tables and allows each test to be completely isolated from the others. After each test a call to teardown() is made. This resets the database contents and is another step in isolating the tests from one another. 

For the Company model there are two types of tests. One type creates new model instances, adds them to the database, and confirms they can be queried for. Another type of test ensures that companies with duplicate company_ids can’t be inserted.

For the Game model there are three types of tests. One type creates new games, adds, and queries for them, just like for the Company model. Another type ensures that games with duplicate game_ids can’t be inserted. A third type ensures that games can’t be added if they reference a company that doesn’t exist. 
For the Genre and Platform models there are two types of tests. One makes sure they can be created, added, and queried for. Another ensures that they are unique based on their genre_id and platform_id, respectively.

For the Game_Genre model tests ensure they can be created, added, and queried for. Tests also ensure that when creating a game_genre the game exists as well as the genre.
For the Game_Platform model tests ensure they can be created, added, and queried for. Tests also ensure that when creating a game_platform the game exists as well as the platform.

##Critique of our website
1. ###What did we do well?
BananaFish is a useful database for finding information about games, companies, and jobs. It gives the user a great way to research games and learn more about them before they buy them. It also allows them to find out what companies make these incredible video games and shows them jobs that they can apply for. We have a nice design across each tab on the website, created unit tests to test the models, and implemented search so the user can search our database in the future if it gets a lot larger.

2. ###What did we learn?
We learned how to use API's, create a database, a front end website, how to test models, how to host a virtual machine on Rackspace, how to use Twitter Bootstrap, and AngularJS.

3. ###What can we do better?
We could have added more graphics and crazy animations like some of the other projects, but the most important takeaway from this project was to learn the technologies and how they all fit together so that we can use them in real life and have a head start.

4. ###What puzzles us?
During our expedition, our get requests to the API's we were using stopped working and that wasted a lot of time trying to restore it back to normal.


##Critique of the Elementalists' Periodic Table Website

1. ###What did they do well?
They have a really neat periodic table that is interactive on their home page. Clicking on a box takes you to that element's model page. At the bottom of each element, there is an embedded YouTube video showing the element in real life which is really cool since we don't interact with every element in every day life. 


2. ###What did we learn from their website?
They incorporated a search directly into their navigation bar. That is something that would have been useful for us to use too. Secondly, their about page is connected to each of the member's LinkedIn, Google Plus, and Instagram. Adding links to their LinkedIn profiles allows recruiters to see who did this work and may help their portfolios, however the Google Plus and Instagram are kind of unprofessional to add. 

3. ###What can they do better?
Their use of another group's api (Fun Run) crashed when we viewed it. From our understanding, it is supposed to show a Google map of the U.S. where you can see different marathons. It would be neat if their map worked. Also, they had a tab that showed a timeline of all the elements. While impressive, it is a very long page. This should have been reduced to timelines of each element or timelines of each periodic group. They have a tab called "charts" that only has one pie chart of "liquid", "solid", and "gas." It isn't entirely intuitive what that chart is trying to show, so they could have a label above the chart and a description on how to use it.

4. ###What puzzles us about their website?
As stated previously, their tab about "charts" is misleading because it only has one chart and has no labels stating what it is. Their Apiary and Github links are shoved all the way at the bottom of the page and in the corner, which is hard to find if you're trying to find their source code and API to use. 

##**Search**
###Overview
Our site features a multi-word search that can search for text contained in the Games, Companies, and Jobs models. For the Games models, search terms entered by the user can match against the name, deck (short description), and description of a game. For the Companies models a user's search terms can match against name, deck, and description of a company. Finally, concerning the Job models, search terms can be matched against the job title, description, location, and company.

###Search Parameters
A GET request to /api/v1/search/ will return the search results. This request takes a GET parameter "s". "s" is set the the search terms entered by the user. Leaving out "s" or failing to give it a value causes "results" in the response to be set to an empty list. The user's search terms are url encoded and "s" is set to this encoding.

###Search Implementation
The Games, Companies, and Jobs models are first searched for text exactly matching the user's search string. The models are searched using postgres pattern matching using "ilike." Our search is case insensitive at the moment. 

After records containing text matching the search string exactly are found, models are then searched for text containing all search terms, regardless of order. Pattern matching based on this criteria will also match against records obtained in the first search, so records in this second search are only added to search results if they were not found in the first search.

Finally, models with text containing some of the terms are searched. Records obtained in this search phase will also include records obtained in the first and second phases, so these records are only added to the search results if they were not found in the first and second search. 

###Search Results
The search results is a json object with one member "results." "results" is set to a json array where the elements represent the models that contain text that matches or partially matches the user's search terms. Each element in this array will contain the members "context", "id", "name", "result_type", and "type". "context" is a string that shows where the search terms appear in the model's text. "id" is the id of the model. "name" is the name of the model. "result_type" species whether all or some of the search terms appear in the model. The possible values for this are "AND" and "OR". "type" is set to either "games", "companies", or "jobs". This is used to tell the front-end which resource to query on our api for more details on the model returned.

