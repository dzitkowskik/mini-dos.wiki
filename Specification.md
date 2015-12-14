# Short description

Distributed database build on SQLite, which can execute SQL statements in persistent and consistent way.

This project will consist of three modules:
  * **Client:** simple console (example) application where end user can send SQL statements to be executed on our distributed database. Statements will be executed synchronously and result will be printed to the console.
  * **Master:** this program will also be visible as console application where administrator can execute commands on our distributed system, like kill node A. It is also an RMI server which contains interfaces for internal system communication. It will store metadata and schedule tasks from end users.
  * **Node:** worker node which will execute tasks scheduled by master, and store actual data.

# Functional specification

We want to handle all standard SQL queries that SQLite can handle in exception for subqueries in some situations:

## Prioritization of MoSCoW requirements

### Must have

A single master system, but with multiple Nodes. With following features:
  * Replication with configurable replication factor, with fault tolerance - when node dies, master schedules replication of data it contained, retrieved from other node, to a different one. In that way we want to always have RF copies of data.
  * At least FIFO consistency with full client consistency. All single client calls will be synchronous. But calls from many clients will be concurrent.
  * Provide nearly full SQL support, that can be handled by SQLite, without subqueries and altering:

    ```sql
    SELECT a.id, COUNT(*)
    FROM a LEFT JOIN b
    ON a.ex_id = b.id
    WHERE a.x = b.y
    GROUP BY a.id;
    ```
    ```sql
    UPDATE a
    SET value = 1
    WHERE a.x = true;
    ```
    ```sql
    DELETE FROM a;
    ```
    ```sql
    CREATE TABLE TEST(
        ID   INT  PRIMARY KEY NOT NULL,
        NAME TEXT             NOT NULL
    );
    ```
    ```sql
    INSERT INTO TEST
    VALUES(5, 'test');
    ```

  * Fault tolerant from hanging and dying nodes. When node dies or hangs for too long. He is detached, his data is replicated and tasks he was working on are restarted.
    * Fault tolerant communication, if there is problem with communication that can be handled correctly in reasonable time it will, otherwise such part of the system (node) will be considered dead.
  * All programs must work on most operating systems like: OS X, Linux and Windows - portability.
  * Logging support - programs will log their work to system syslog, console or file, which will be configurable.
  * Persistent storage - if client get information that his insert, create or whatever succeeded, then even after rebooting the whole system, user will be able to select that data in the state he left it.
    * However it does not apply in case of Master failure. If master won't be properly closed - for example if it dies, then whole system must be considered broken and cannot be recovered. We imply that master server never fails.
    * There will be a way to properly close server, saving his state.

A continuous integration system for building and unit testing the project.
A bunch of integration and system tests confirming the performance and reliability of the system.

### Should have

We should be able to add and remove nodes to/from working system, without breaking
down the system nor destroying consistency of the data inside our DOS. Also many
fault tollerance issues should be solved like: failing node, overloaded node or not responding node.
This issues should be solved without loosing consistency of the data inside our system.

We should also have some additional features like:
  * Support for subqueries in SELECT statements and support for ALTER TABLE statements
  * Dockerizing architecture - all components can be deployed as dockers.
  * Distributed logging architecture - using docker technology, logging in the system will be centralized using ELK design (ElasticSearch, LogStash, Kibana)
  * Master backup
    * Because the fact that if master fails in our system, whole database will be broken (single point of failure), we should implement his backup.
    * In case of failure master can be recovered from last backuped state (probably automatically)
    * Backup is the mirror of master server on the other machine
  * Master console commands
    * Listing and killing nodes registered in master
    * Performing a backup
    * Printing system state (nodes, pending tasks, task history and so on)
    
Moreover we should have automated integration and component tests that can show
availability and fault tolerance of our system. Some of them should be integrated
with continuous integration service.

### Could have

Architecture with multiple masters:
  * We could have many nearly independent masters who can concurrently handle requests
  from many clients, propagated to them through very fast proxy.
  * High fault tolerance without any single point of failure - every single piece of
  the system can fail without breaking down whole system and data consistency - only
  slowdown of a system is possible.
  * Scallability of number of masters as well as number of nodes nearly without limit.   

Installation system that allows in easy way to deploy, install and configure system
on all operating systems that are able to run docker.

### Won't have

For sure in this project we won't implement any sort of transactions, nor T-SQL support.
We also won't assure full SQL support especially if we consider nested subqueries.
We also won't implement more sophisticated clients or client API's other than simple
execute sql sended as text with result also as text. We won't also acheve very good
performance because of the fact that a lot of data will be sent between nodes. So
performance can be major drawback of our system. But because of high scallability this,
can be partially solved by getting many nodes and many masters to work.
