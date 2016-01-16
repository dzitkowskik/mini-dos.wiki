# Technical details
## Statements

Simplified SELECT process looks like that:     

1. Coordinator node gets the select request.     
2. It parses the select query to get the involved tables.     
3. It sends a resquest to master to get create table statements of the tables and the nodes which have them.     
4. It creates the tables in in-memory database.     
5. For each table:   
  1. It orders all nodes pointed by master to execute `SELECT * FROM <table>`.     
  2. The resulting ResultSet is serialized and sent to coordinator node.     
  3. For each ResultSet received, its data is imported (unserialized data) to a temporal table `tableName_vx` where `x` is the version.     
  4. All the versions of each table are merged into a table `tableName_tmp`.     
  5. The latest versions of each row are inserted into `tableName`. 
6. Perform sql query (SELECT from client) on in memory db.     
7. Close in-memory db.     
8. Return results.     
   
Here when new node is registered master sends to him all saved statements   
to execute, and only if it succeeds it is made active     
   
   
## Node recovery in scope of replication implementation

1. Master in pinging nodes every `spanPingingTime` milliseconds.
2. When master cannot ping a node `REMOTE_EXCEPTION` or the node doesn't answer in time (`timeout` milliseconds) `TIMEOUT_EXPIRED`:
  1. Master marks that node has down. That means that node won't be used in any operation. But if it was needed in some operation, the node is mark as `needResetData`, because its data could not be consistent anymore. Master keeps pinging.
  2. If nodes recovers:
    + If `needResetData == true` -> master sends it a request to reset all its data. Node drops all the tables it has and creates all the tables sent by master (because during the down time new tables could have been created). Task finish. It works as follow:

1. Master in pinging nodes every `spanPingingTime` milliseconds.
2. When master cannot ping a node `REMOTE_EXCEPTION` or the node doesn't answer in time (`timeout` milliseconds) `TIMEOUT_EXPIRED`:
  1. Master marks that node has down. That means that node won't be used in any operation. But if it was needed in some operation, the node is mark as `needResetData`, because its data could not be consistent anymore. Master keeps pinging.
  2. If nodes recovers:
    + If `needResetData == true` -> master sends it a request to reset all its data. Node drops all the tables it has and creates all the tables sent by master (because during the down time new tables could have been created). *Can be improved to not need to delete all data*.
    + If `needResetData == false` -> continues as normal.
  3. If the number of retry attempts is greater than `maxRetryAttempts`, the node is unregistered from master:
    + Master seeks all data node had (which rowIDs from each table).
    + Unregisters node from `NodeManager`.
    + Deletes all records of node from in-memory db of master.
    + Chooses a new node where to replicate the data node had to maintain the `replicationFactor`. This node collects the data and stores it.
    + Replication task finished