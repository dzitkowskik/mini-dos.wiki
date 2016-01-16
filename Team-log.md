|	TIME    |	MESSAGE LOG                                                                                                                     |
|-----------|:----------------------------------------------------------------------------------------------------------------------------------|
|15-10-2015	|	We started using Slack for team communication (https://slack.com/) - created team mini-dos										|
|15-10-2015	|	Created github repository for the project: https://github.com/dzitkowskik/mini-dos												|
|15-10-2015	|	Created waffle for issue tracker and task manager: https://waffle.io/dzitkowskik/mini-dos										|
|15-10-2015	|	Created travis for continous integration: https://travis-ci.org/dzitkowskik/mini-dos											|
|15-10-2015	|	Integration of waffle and travis with github repository																			|
|15-10-2015	|	Created slack for group chatting (our way of communication and meetings): https://mini-dos.slack.com 							|
|21-10-2015	|	Session with Ozan to find out which kind of architecture we would like to implement												|
|21-10-2015	|	Gathering information with Ozan about distributed systems and how to implement them												|
|21-10-2015	|	We try to answer following questions:																							|
|		   	| 	   1. How to parse an SQL query?																								|
|		   	|	   2. How does the node know what data he needs to answer query?																|
|		   	|	   3. How node can find out where all parts of data he needs are? In which nodes?												|
|		   	|	   4. How we will implement message passing?																					|
|		   	|	   	- it is question about communication mechanism?																				|
|		   	|	   5. How will we replicate the data?																							|
|		   	|	   	- probably full replication is not a good idea but it is the simplest														|
|		   	|	   6. What should be done and how when one node crashes?																		|
|		   	|	   7. What proxy will we use to distribute requests to nodes?																	|
|		   	|	   8. How we will monitor the state of our system?																				|
|28-10-2015	|	Karol decided to use ELK stack for logging in our distributed system (ElasticSearch + LogStash + Kibana) (https://www.elastic.co/)	|
|28-10-2015	|	Karol decided we will use Docker for easy deployment of our application and easier testing (https://www.docker.com/)				|
|28-10-2015	|	Add integration between slack and git repository (we see commits as messages in slack communicator)								|
|30-10-2015	|	Meeting with all group members in order to try answer above questions															|
|30-10-2015	|	We decided to use SQLite as a base database for all nodes																		|
|30-10-2015	|	We decided to use architecture with central server - scheduler and nodes registered in it - tasks								|
|30-10-2015	|	We choosed roles for group members:																								|
|			|	   a) Karol Dzitkowski - Project Manager + (Presentation + Repository Manager)													|
|			|	   b) Dawid Pachowski - testing 																								|
|			|	   c) Ozan Oz - Documentation + Presentation																					|
|			|	   d) David Miguel - Database engineer																							|
|30-10-2015	|	Add folowing roles:																												|
|			|	   a) Scheduler programmer (who is responsible for master node) - David Miguel													|
|			|	   b) Task programmes (who is responsible for slave nodes) - Ozan Oz 															|
|			|	   c) Integration provider (who is responsible for proper integration - comminication between nodes) - Dawid Pachowski			|
|30-10-2015	|	We divided project into two phases:																								|
|			|	   a) Working distributed database with single master node and many slaves with replication factor, 							|
|			|	      and with data register (where each row in db is located) in one table in master 											|
|			|	   b) Try to multiply master nodes to remove single point of failure - so many masters and many nodes. We use proxy to 			|
|			|	      split traffic to different master nodes.																					|
|05-11-2015	|	Karol created instruction how to use docker and elk stack for logging with samle java app in docker container to log sth 			|
|06-11-2015	|	Half a day meeting with all group members with discussion about db consistency and tutorial about docker  			|
|06-11-2015	|	Created first issues about documentation and travis 			|
|07-11-2015	|	Integration with travis (building sample java application) with sample test passing for node and master (by David Miguel) 			|
|09-11-2015	|	Ozan wrote first documentation +(with mine and David Miguel's comments) 			|
|10-11-2015	|	Start working on Functional Specification (Issue #4) with MoSCoW method 			|
|12-11-2015	|	David Miguel moved documentation to wiki on github (https://github.com/dzitkowskik/mini-dos/wiki)[https://github.com/dzitkowskik/mini-dos/wiki]			|
|09-11-2015	|	We choosed Maven for build manager for our JAVA projects 			|
|09-11-2015	|	Created more tasks to do for the project (#7 - #15) - we start implementing our project 	|		|14-11-2015     |       We choosed Java RMI for our communication middleware, and Dawid P. implemented simple communication example |
|15-11-2015     |       Karol wrote a simple timetable of checkpoints and what we should achieve untill certain dates       |
|16-11-2015     |       We meet to establish interfaces between parts of our system using Java RMI (we started writing interfaces documentation - how we communicate... |
|16-11-2015     |       Project structure was created with separate packages for node, master, client and communication |
|16-11-2015     |       We also established git branch structure we will use (master + develop + <user_name>)           |
|17-11-2015     |       We start using java 8 and start implementing client and master parts                            |
|21-11-2015     |       Karol implemented simple client which can send string (sql query) do master server                  |
|22-11-2015     |       We have working simple insert to one node, node can register, and request is passed to node     |
|24-11-2015     |       We get a problem with communicating between different machines using Java RMI, processes in the same Machine can still connect and communicate  |
|29-11-2015     |       We postponed next checkpoint to 04.12.2015 (most of things in master was implemented, while issues for node were not) also communication have still issues with connection between machines  |
|02-12-2015     |       Karol implemented most of Ozan's issues instead of him. - implemented inserts in node with replication (without 2 phase commit yet), implemented simple create table, sql parsing (using jsqlparser) and then used Visitor Pattern to handle different sql types (CREATE, INSERT, SELECT, ...) differently also added SqLite and Configuration File |
|02-12-2015     |       Many more issues created    |
|06-12-2015     |       Ozan resigned from the project, his tasks where rescheduled for others    |
|06-12-2015     |       I created functional specification using MoSCoW method    |
|07-12-2015     |       We try to implement as much as we can. We implemented inserts with 2 phase commit, creation of the tables (in all nodes) as well as some basic tests, integrated with travis    |
|08-12-2015     |       First code submit - we presented our progress to the teacher, we also discussed an approach for integration and component tests using docker containers and travis CI    |
|09-12-2015     |       Both Davids start to implement Ozan's issues, we are solving selects from multiple nodes|
|09-12-2015     |       Serializing ResultSet to send query result from node to node solved using DBUtils |
|12-12-2015     |       David made a major progress in implementing Select queries in the system    |
|12-12-2015     |       We agreed how to merge results from many nodes and perform select query on created memory db    |
|14-12-2015     |       Yeah! We have a first integration test! https://travis-ci.org/dzitkowskik/mini-dos/builds/96647931 |
|14-12-2015     |       Select query are implemented and scheduled for testing |
|15-12-2015     |       Joins are working in selects - we can also choose which columns to get |
|15-12-2015     |       Created first version of TEST documentation, we agreed that we need some tests tutorial  |
|16-12-2015     |       We decided to use mockito http://mockito.org/ + add test documentation to wiki  |
|17-12-2015     |       Guide for testing appears  https://github.com/dzitkowskik/mini-dos/wiki/Guide:-Testing |
|18-12-2015     |       Created more issues for holidays + summing up what we did and what has to be done      |
|29-12-2015     |       We come back to work after break  - new tests appear using dockers     |
|29-12-2015     |       Karol does overall checkout of system features and issue some bugs          |
|04-01-2016     |       More issues created for BUGS and alter statements    |
|05-01-2016     |       David fixed issued bugs, we can keep working   + more issues appear    |
|07-01-2016     |       Added guide how setup ITest. https://github.com/dzitkowskik/mini-dos/wiki/Guide:-Testing  |
|11-01-2016     |       The meeting on 12-01 cancelled, we decided we will do everything we can until 18th   |
|12-01-2016     |       Closing node failure issues and issues about alter/create, delete, drop statements     |
|12-01-2016     |       Found tc: http://stackoverflow.com/a/615757 which will help us to simulate packet delay and loss for UDP and TCP on Linux to measure the performance of an application. |
|13-01-2016     |       Replication in case of node crash and node recovery done    |




