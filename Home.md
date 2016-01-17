* **[Introduction](#introduction)**
* **[Phase 1](#phase-1)**
	* [Architecture](#architecture)
		* [Master](#master)
		* [Nodes](#nodes)
		* [Workflow](#workflow)
	* [SQL queries](#sql-queries)
		* [Insert](#insert)
		* [Update](#update)
		* [Delete](#delete)
		* [Select](#select)
	* [Consistency](#consistency)
		* [FIFO Consistency](#fifo-consistency)
		* [Client Centric Consistency](#client-centric-consistency)
			* [Monotonic Reads](#monotonic-reads)
			* [Monotonic Writes](#monotonic-writes)
			* [Read Your Writes](#read-your-writes)
			* [Writes Follow Reads](#writes-follow-reads)
	* [Technology](#technology)
		* [Major Technical Assumptions](#major-technical-assumptions)
		* [Used technology](#used-technology)
			* [Environment](#environment)
			* [Application](#application)
			* [Team](#team)
* **[Phase 2](#phase-2)**
* **[Specification](https://github.com/dzitkowskik/mini-dos/wiki/Specification)**
* **[Technical guides](#technical-guides)**
	* [How to use Git and Github](https://github.com/dzitkowskik/mini-dos/wiki/Guide:-Git-&-Github)
	* [How to use Docker](https://github.com/dzitkowskik/mini-dos/wiki/Guide:-Docker)
	* [How to use SLF4j and Log4j](https://github.com/dzitkowskik/mini-dos/wiki/Guide:-SLF4j-&-Log4j)
	* [Testing](https://github.com/dzitkowskik/mini-dos/wiki/Guide:Testing)
* **[Team log](https://github.com/dzitkowskik/mini-dos/wiki/Team-log)**
* **[Technical details](https://github.com/dzitkowskik/mini-dos/wiki/Technical-Details)**
* **[Interfaces](https://github.com/dzitkowskik/mini-dos/wiki/Comunication)**

_ _ _

# Introduction

Our goal is to create distributed database focusing on **fault tolerance, ease of deployment and scalability**. All the data will be replicated in several nodes, improving the performance and protecting the availability of applications. The stack of technologies that we will use will reduce the cost of deployment. Furthermore, it will enable database scale up instantly and database scale out transparently.

**Our project has 2 phases**. After we complete Phase 1, if there is enough time left, we will start working on Phase 2. If we do not have time for completing the second phase successfully, we will, at least, add a backup master node to the first phase.

In what follows we shall explain both phases.

# Phase 1

## Architecture
![Architecture Phase 1](https://raw.githubusercontent.com/dzitkowskik/mini-dos/master/docs/img/Architecture_P1.png)

In this phase we are going to have one Master node and *x* nodes. As we can see, there is a single point of failure. This deficiency will be fixed in the Phase 2.

### Master

Master is charged with leadership nodes and control the proper operation of the system. It receives the requests of clilents via a command line and used the nodes to satisfy them. It continually checks the status of the system (number of nodes, status of the nodes, etc.) and uses a load balancer to spread to work among the nodes.

Nodes do not know where the data is, it is the master node who knows where is every single row of data. When nodes need some data, they ask master and it tells them the nodes who have the data.

The master node has three in-memory tables for doing its work:

1. **Master Table:** Keeps information about all rows, such as: *Row_id, Table_id, Node_id.*
2. **Nodes Table:* *** Keeps information about all the nodes, such as: *Node_id, Node_ip,  status.*
3. **Query Table:** Keeps information about queries, such as: *Query_id, Node_id, Query_Status*.

### Nodes

Nodes are responsible for storing the data and execute the queries. Each node has a SQLite database where it saves part of all the data of the system (depending on the replication factor).

When the master receives a requests, it sends it to a node. This node parses the query and asks master where is the data that it needs. When the node knows it, it asks the nodes who have the data to send it to it. And finally, the node creates a temporal table to execute the query locally.

### Workflow

The architecture works as follows:

1. Client sends the query to the master node via command line application.
2. Master node delivers the query to a node chosen by load balancer, without parsing the query.
3. The slave node parses the query.
4. It asks the master node to/from which nodes it should copy/read the data.
4. Master sends the answer back to the node (*i.e. where is data from tables A and B, it answers A is on ip1: 12.123.123 and ip2: 13.123.123.3, B is on ip1: 191.21.123.33 or if master is asked where to put 10 000 new records to table A? Master answers: to nodes with ip 312.31.312.3, 12.123.132.31 etc.*)
5. Node asks for the data to the nodes pointed out by master and collects it.
6. It creates a temporary table with all the data.
7. It executes the query locally and sends the result to master who delivers it to the client.

## SQL queries

Our distributed operating system supports all the SQL set except subqueries. The queries are parsed in slaves nodes and finally handled by SQLite. IMPORTANT: `row_id` and `version` are not allowed as colum names!

An example of supported query:

```sql
SELECT ID, SUM(money)
FROM A LEFT JOIN B ON A.externalId = B.Id
WHERE A.time > '12-12-2015' AND B.sth > 3;
```

### Insert

For INSERT many values, the node asks master for a list of nodes to insert new data to table X, master gives him a list and node asks those nodes through internal API to insert this data to their storage.

Master node also gives version_id, a precise timestamp for the new data and it is stored in slave nodes as an additional column. In this way, if we have the same row more than one, we can know the latest version.



### Update

For UPDATE, node asks master for the locations of the rows he wants to update. Master tells him which nodes have those rows, and node sends the UPDATE query to those nodes  through internal API.

### Delete

For DELETE, node asks master for the locations of the rows he wants to delete. Master tells him which nodes have those rows, and node sends the DELETE query to those nodes.

### Select

For SELECT, node asks master for the locations of the selected rows. Master answers that request. Node asks for the rows from the nodes that master told him. It collect the rows and puts them into a temporary table. If it recives more than one version of a row, it takes the latest version according to the version_id colum. Finally, the node executes the query locally.

When any of these operation is completed the node sends the result to master, master stores this information in its table and responses success to client. If something fails before, master sends failure message to client.

## Consistency

Our distributed data base supports the following consistency levels:

### FIFO Consistency

All write operations from one process will be seen by all other processes in the order they were issued, but there are no constraints on the order of write operations issued by different processes.

### Client Centric Consistency

#### Monotonic Reads

After a read operation returns the new value of data, no other read will return the old value. We provide this by using version numbers. In cases when there are more than one copy of the same row, we check the latest version.

#### Monotonic Writes

Writing operations are synchronous in a process, one must complete before the other writing operation starts.

#### Read Your Writes

After a successful write operation, new data is being seen by read operations.  Write and read operations are synchronous by the same process.

#### Writes Follow Reads

A write operation following a read operation by the same process modifies the same or newer version of data.

## Technology

### Major Technical Assumptions

- We have a big server room with many machines
- We have 1 gigabit internet between nods
- We have Docker installed in our servers.
- We have a lot of RAM on our servers

### Used technology

#### Environment

- Virtual box
	- https://www.virtualbox.org/
- Ubuntu 14.04
	- http://www.ubuntu.com/
- Java 8
	- https://www.java.com/
- Docker
	- https://www.docker.com/
- ELK distributed logging (Elasticsearch, Logstash, Kibana)
	- https://www.elastic.co/
- Git
	- https://git-scm.com/
- Travis CI
	- https://travis-ci.org/

#### Application
- SLF4j (logger)
	- http://www.slf4j.org/
- SQLite (data base)
	- https://www.sqlite.org/
- SQLite JDBC Driver
	- https://github.com/xerial/sqlite-jdbc
- JSqlParser (parser)
	- https://github.com/JSQLParser/JSqlParser/
- JUnit 4
	- http://junit.org/
- Mokito
	- http://mockito.org/

#### Team

- Github
	- https://github.com/
- Slack
	- https://slack.com/
- Waffle
	- https://waffle.io/

# Phase 2

![Architecture Phase 1](https://raw.githubusercontent.com/dzitkowskik/mini-dos/master/docs/img/Architecture_P2.png)

The main difference in this phase is we have more than one master node and a proxy. By using more than one master node, we get rid of single point of failure and increase the fault tolerance.

Our challenge in this step is setting the clock synchronization to avoid time stamp inconsistencies when we are inserting/updating rows in our nodes. We use very precise timestamp as some 64bit or 128bit integer and it will be a logic clock.

We are planning to use Lamport's Algorithm to set the logical clocks.

Masters will have additional tables and all masters will have to be registered in all others before starting work. Moreover they will synchronize fully their internal tables.

# Technical guides

- [How to use Git and Github](https://github.com/dzitkowskik/mini-dos/wiki/Guide:-Git-&-Github)
- [How to use Docker](https://github.com/dzitkowskik/mini-dos/wiki/Guide:-Docker)
- [How to use SLF4j and Log4j](https://github.com/dzitkowskik/mini-dos/wiki/Guide:-SLF4j-&-Log4j)