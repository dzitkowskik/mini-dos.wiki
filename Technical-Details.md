## Statements

SELECT process looks like that:     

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
   
   
## Node crash and recovery in scope of replication implementation

1. Master in pinging nodes every `spanPingingTime` milliseconds.
2. When master cannot ping a node `REMOTE_EXCEPTION` or the node doesn't answer in time (`timeout` milliseconds) `TIMEOUT_EXPIRED`:
  1. Master marks that node has down. That means that node won't be used in any operation. But if it was needed in some operation, the node is mark as `needToUpdate`, because new tables could have been created during down time. Master keeps pinging.
  2. If nodes recovers:
    + If `needToUpdate == true` -> master sends it a request to update its tables. Master sends node all create tables statements and node create the tables it doesn't have. Data of node can be outdated but as the selects are run in more than one node, the latest version will always be returned.
    + If `needToUpdate == false` -> continues as normal.
  3. If the number of retry attempts is greater than `maxRetryAttempts`, the node is unregistered from master:
    + Master seeks all data node had (which rowIDs from each table).
    + Unregisters node from `NodeManager`.
    + Deletes all records of node from in-memory db of master.
    + Chooses a new node where to replicate the data node had to maintain the `replicationFactor`. This node collects the data and stores it.
    + Replication task finished :)

## Master backup
1. When you enter `b` in master, a backup is created. It contains three files:
   * `backup_imdb.db`: in-memory master database backup.
   * `backup_nodes.db`: registered nodes backup.
   * `backup_tasks.db`: tasks backup.
2. When you enter `r` in master, a backup is restored (the three files must be in the root directory of the project):
   * `backup_imdb.db`  is restored.
   * `backup_nodes.db`  is restored.
   * `backup_tasks.db`  is restored.
   * For each registered node, master call `updateMaster()` to update the new master interface in nodes.

## Task handling
1. Master get an `ExecuteSQLRequest`.
2. It creates a new task assigned to a coordinator node.
3. If the task is completed without errors, results are sent to client.
4. If the task fails due to an user error (like an illegal sql query), the error is sent to client.
5.  If the task fails due to system errors (like a node crash), master tries to run the sql query again:
   * A new task is created assigned to a new coordinator node. 
6. If the task fails again and the number of retry attempts is greater than `maxTaskRetryAttempts`, master gives up and sends the error to client.