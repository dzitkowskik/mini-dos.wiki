# Interfaces documentation

This project consist of three programs communicating using JAVA RMI framework.
Communication server is hosted in `Master` program, which IP and PORT are known to
all other connecting programs such as `Clients` and `Nodes`. Master also stores
all interfaces of `Nodes`. When node wants to communicate with other `Node`, it
usually gets interfaces it needs from Master.

# Detailed specification of interfaces

All communication interfaces and data transfer objects are defined in separate
project called `pl.pw.edu.mini.dos.communication`.

## DTOS
```java

// Indicates if and what type of error occured in the system
enum ErrorEnum {
    NO_ERROR,
    ANOTHER_ERROR,
    HOST_IS_UNAVAILABLE,
    TIMEOUT_EXPIRED,
    REMOTE_EXCEPTION,
    SQL_EXECUTION_ERROR,
    SQL_PARSING_ERROR,
    TABLE_NOT_EXIST,
    REGISTRING_TABLE_ERROR,
    NOT_ENOUGH_NODES
}

// Class implementing how to handle special errors that occured in the system
public class ErrorHandler {
    public static void handleError(Throwable e, boolean ifExit);
}

// Names of services
public class Services {
    public static final String MASTER = "master";
    // NodeMasterInterface & ClientMasterInterface
}

// Used for sending query results between parts of the system
public class SerializableResultSet implements Serializable {
    List<String> columnsTypes;
    List<String> columnsNames;
    List<Object[]> data;
}

// Used to store data for a record
public class Record implements Serializable {
    HashMap<String, String> map;
}
```

## Client to Master interface

Very simple interface that allows end user (`Client`) to execute SQL query on
the system through `Master`. `Client` sends sql query as text and receives result
also as a text, additionally he gets an error indicator.

```java

/**
 * Client to Master communication interface
 */
public interface ClientMasterInterface {
    /**
     * Execute SQL query on Master as a Client.
     * @param executeSQLRequest
     * Data for executing request.
     * @return
     * Result of query.
     */
    ExecuteSQLResponse executeSQL(ExecuteSQLRequest executeSQLRequest);
}

public class ExecuteSQLRequest {
    String sql;
}

public class ExecuteSQLResponse {
    String response;
    ErrorEnum error;
}
```

## Master to Node interface

Interface that allows master to send commands to registered nodes. It can get
information (`Status`) about registerd node, create tables or execute any query,
on selected node.

```java
/**
 * Master to Node communication interface
 */
public interface MasterNodeInterface extends Remote {
     /**
      * Execute SQL query on RegisteredNode as a Master.
      *
      * @param executeSQLOnNodeRequest Data for executing query.
      * @return Result of query.
      */
     ExecuteSQLOnNodeResponse executeSQLOnNode(ExecuteSQLOnNodeRequest executeSQLOnNodeRequest)
             throws RemoteException;

     /**
      * When a node registers in Master, Master tells it to create a list of tables in its db
      * if node doesn't have them.
      * @param executeCreateTablesRequest list of create tables statements
      * @return result
      */
     ExecuteCreateTablesResponse createTables(ExecuteCreateTablesRequest executeCreateTablesRequest)
             throws RemoteException;

     /**
      * Send request for status on RegisteredNode. Mainly check is alive.
      *
      * @param checkStatusRequest Now this is empty class.
      * @return Status of RegisteredNode.
      */
     CheckStatusResponse checkStatus(CheckStatusRequest checkStatusRequest)
             throws RemoteException;

      /**
      * Send a request to kill the node.
      *
      * @param killNodeRequest -
      * @return status
      */
      KillNodeResponse killNode(KillNodeRequest killNodeRequest)
            throws RemoteException;

      /**
      * Send a request to replicate the given rows of tables in a given node.
      *
      * @param replicateDataRequest -
      * @return status
      * @throws RemoteException
      */
      ReplicateDataResponse replicateData(ReplicateDataRequest replicateDataRequest)
            throws RemoteException;

      /**
      * Send a request to a node to delete all the data it has.
      *
      * @param resetDataRequest -
      * @throws RemoteException
      * @ status
      */
      ResetDataResponse resetData(ResetDataRequest resetDataRequest)
            throws RemoteException;
}

// Request about status of the node
public class CheckStatusRequest implements Serializable {
}

// List of create stataments of all the tables
public class ExecuteCreateTablesRequest implements Serializable {
    List<String> createTableStatements;
}

// If creation of tables succeeded
public class ExecuteCreateTablesResponse implements Serializable {
    ErrorEnum error;
}

// Information about status of the node
public class CheckStatusResponse implements Serializable {
    double loadAverage;
    long dbSize;
    long memory;
}

public class ExecuteSQLOnNodeRequest implements Serializable {
    String sql;
    Long taskId;
}

public class ExecuteSQLOnNodeResponse implements Serializable {
    String result;
    ErrorEnum error;
}

public class KillNodeRequest implements Serializable {
}

public class KillNodeResponse implements Serializable {
}

public class ReplicateDataRequest implements Serializable {
    Long taskId;
    /**
     * Nodes which have the data. Table -> nodes.
     */
    Map<String, List<NodeNodeInterface>> tableNodes;
    /**
     * Table -> list of rowsIDs.
     */
    Map<String, List<Long>> tablesRows;
    List<String> createTableStatements;
}

public class ReplicateDataResponse implements Serializable {
    ErrorEnum error;
}

public class ResetDataRequest implements Serializable {
    List<String> tables;
    List<String> createTableStatements;
}

public class ResetDataResponse implements Serializable {
    ErrorEnum error;
}
```

## Node to Master interface

Allows node to communicate with `Master`. Master has information about all system
metadata, so this interface provides some access to it through special API.

```java
/**
 * Node to Master communication interface
 */
 public interface NodeMasterInterface extends Remote {
     /**
      * Register RegisteredNode on Master.
      * @param registerRequest
      * Now is empty.
      * @return
      * If register was successful.
      */
     RegisterResponse register(RegisterRequest registerRequest)
             throws RemoteException;

     /**
      * Request for metadata to execute insert query.
      * @param insertMetadataRequest
      * Information which metadata needs.
      * @return
      * Received metadata.
      */
     InsertMetadataResponse insertMetadata(InsertMetadataRequest insertMetadataRequest)
             throws RemoteException;
     /**
      * Request for metadata to execute select query.
      * @param selectMetadataRequest
      * Information which metadata needs.
      * @return
      * Received metadata.
      */
     SelectMetadataResponse selectMetadata(SelectMetadataRequest selectMetadataRequest)
             throws RemoteException;

     /**
      * Request for metadata to execute update query.
      * @param updateMetadataRequest
      * Information which metadata needs.
      * @return
      * Received metadata.
      */
     UpdateMetadataResponse updateMetadata(UpdateMetadataRequest updateMetadataRequest)
             throws RemoteException;
     /**
      * Request for metadata to execute delete query.
      * @param deleteMetadataRequest
      * Information which metadata needs.
      * @return
      * Received metadata.
      */
     DeleteMetadataResponse deleteMetadata(DeleteMetadataRequest deleteMetadataRequest)
             throws RemoteException;

      /**
      * Request for metadata to manage tables. - it is used for create table,
      * as well as create index, alter table and similar statements
      * @param tableMetadataRequest
      * Information which metadata needs.
      * @return
      * Received metadata.
      */
      TableMetadataResponse tableMetadata(TableMetadataRequest tableMetadataRequest)
             throws RemoteException;
}

public class DeleteMetadataRequest implements Serializable {
    String table;
}

public class DeleteMetadataResponse implements Serializable {
    List<NodeNodeInterface> nodes;
    ErrorEnum error;
}

// Node asks for metadata for insertion to a table
public class InsertMetadataRequest implements Serializable {
    String table;
}

// Insert requested data with special generated rowId (our internal version)
// To selected nodes, it also sends if all necessary steps in Master for that
// insertion succeeded
public class InsertMetadataResponse implements Serializable {
    Long rowId;
    List<NodeNodeInterface> nodes;
    ErrorEnum error;
}

// Try to register in the system
public class RegisterRequest implements Serializable {
    MasterNodeInterface nodeInterface;
}

// Is register successful
public class RegisterResponse implements Serializable {
    public ErrorEnum error;
}

// Node asks master for metadata about those tables
public class SelectMetadataRequest implements Serializable {
    List<String> tables;
}

// Metadata about requested tables
public class SelectMetadataResponse implements Serializable {
    Map<String, List<NodeNodeInterface>> tableNodes; // Table -> nodes
    List<String> createTableStatements;
    ErrorEnum error;
}

public class TableMetadataRequest implements Serializable {
    String table;
    String tableStatement;
}

public class TableMetadataResponse implements Serializable {
    List<NodeNodeInterface> nodes;
    ErrorEnum error;
}

public class UpdateMetadataRequest implements Serializable {
    List<String> tables;
}

public class UpdateMetadataResponse implements Serializable {
    List<NodeNodeInterface> nodes;
    ErrorEnum error;
}
```

## Node to Node interface

This specifies communication between nodes in the system. This API actually allows
to execute particular tasks on distrubuted database, as Insertion or Deletion of rows,
selects and so on. Requested actions are executed directly on `Node's` database.

```java
/**
 * Node to Node communication interface
 */
 public interface NodeNodeInterface extends Remote {
     /**
      * Execute sql query on another Node using 2 phase commit.
      * Asks another note to execute sql on his sqlite db
      *
      * @param request Data for executing request (sql and taskId).
      */
     ExecuteSqlResponse executeSql(ExecuteSqlRequest request)
             throws RemoteException;

     /**
      * Return the result of executeSql.
      *
      * @param request taskid
      * @return result of the execution
      */
     GetSqlResultResponse getSqlResult(GetSqlResultRequest request)
             throws RemoteException, ExecutionException, InterruptedException;

     /**
      * Asks node who commissioned a task (executeSql) if it should commit
      * sending him result of his query. IF all nodes involved in this
      * "transaction" succeeded then he will get "COMMIT" in return, else "ABORT"
      * It is needed for implementing two phase commit
      *
      * @param request Contains info about taskId and is query succeeded
      * @return If node should commit or rollback his changes
      */
     AskToCommitResponse askToCommit(AskToCommitRequest request)
             throws RemoteException;
}

// 2 phase commit - commit request
public class AskToCommitRequest implements Serializable {
    Long taskId;
    ErrorEnum errorType;
}

// is commit successful
public class AskToCommitResponse implements Serializable {
    boolean commit;
}

// Asks another node co execute requested sql in scope of particular task
public class ExecuteSqlRequest implements Serializable {
    Long taskId;
    String sql;
    NodeNodeInterface coordinatorNode;
}

// Confirm that node received request
public class ExecuteSqlResponse implements Serializable {
}

// Get the result of performed task
public class GetSqlResultRequest implements Serializable {
    Long taskId;
}

// Result of execution of some sql query in scope of particular task
public class GetSqlResultResponse implements Serializable {
    String result;
    SerializableResultSet data;
    ErrorEnum error;
}
```

# Interfaces configuration

* Master
  - must be run with two parameters: Ip and Port (address of the communication server it will create)
  - default ip is `localhost` and port default is 1099
* Client
  - must be run with 3 parameters: It's ip, Master's port and Master's ip
  - by default 127.0.0.1 1099 127.0.0.1
* Node - the same as `Client`
