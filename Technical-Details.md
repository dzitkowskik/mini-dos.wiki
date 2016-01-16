# Technical details
## Statements

Simplified SELECT process looks like that:
  1. Get create table statements from master for needed tables
  2. Create them in in memory database
  3. Execute selects (`select * from table`) in all nodes pointed by master (these which contain that data) for all needed tables
  4. Serialize ResultSets and send it to coordinating node 
  5. Coordinating node inserts (unserialized data) to created tables in in memory db performing distinct on our internal id
  6. Perform sql query (our `SELECT from client`) on in memory db, then return result
* Create table/index, alter, drop statements
  1. Get all available nodes that are registered and active
    - also send query to master - master should save it
  2. Using 2 phase commit try to execute statement in every node
  3. If everything is ok, commit   
   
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
