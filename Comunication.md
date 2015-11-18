```java
package pl.pw.mini.dos.connection;

import java.util.HashMap;

// TODO: How we storage database record in Java? It is ok?
public class Record {
    public HashMap<String, Object> map;
}


// TODO: It's only sample.
enum ErrorEnum {
    HOST_IS_UNAVAILABLE,
    ANOTHER_ERROR
}

// TODO: complete it later.
enum OperationEnum {

}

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
    public String sql;
}

public class ExecuteSQLResponse {
    public String response;
}

/**
 * Master to Node communication interface
 */
public interface MasterNodeInterface {
    /**
     * Execute SQL query on Node as a Master.
     * @param executeSQLOnNodeRequest
     * Data for executing query.
     * @return
     * Result of query.
     */
    ExecuteSQLOnNodeResponse executeSQLOnNode(ExecuteSQLOnNodeRequest executeSQLOnNodeRequest);

    /**
     * Send request for status on Node. Mainly check is alive.
     * @param checkStatusRequest
     * Now this is empty class.
     * @return
     * Status of Node.
     */
    CheckStatusResponse checkStatus(CheckStatusRequest checkStatusRequest); // probably
}

public class ExecuteSQLOnNodeRequest {
    public String sql;
}

public class ExecuteSQLOnNodeResponse {
    public String result;
    public ErrorEnum error;
}

public class CheckStatusRequest {
}

public class CheckStatusResponse {
}

/**
 * Node to Master communication interface
 */
public interface NodeMasterInterface {
    /**
     * Register Node on Master.
     * @param registerRequest
     * Now is empty.
     * @return
     * If register was successful.
     */
    RegisterResponse register(RegisterRequest registerRequest);

    /**
     * Request for metadata to execute insert query.
     * @param insertMetadataRequest
     * Information which metadata needs.
     * @return
     * Received metadata.
     */
    InsertMetadataResponse insertMetdata(InsertMetadataRequest insertMetadataRequest);
    /**
     * Request for metadata to execute select query.
     * @param selectMetadataRequest
     * Information which metadata needs.
     * @return
     * Received metadata.
     */
    SelectMetadataResponse selectMetdata(SelectMetadataRequest selectMetadataRequest);
    /**
     * Request for metadata to execute update query.
     * @param updateMetadataRequest
     * Information which metadata needs.
     * @return
     * Received metadata.
     */
    UpdateMetadataResponse updateMetdata(UpdateMetadataRequest updateMetadataRequest);
    /**
     * Request for metadata to execute delete query.
     * @param deleteMetadataRequest
     * Information which metadata needs.
     * @return
     * Received metadata.
     */
    DeleteMetadataResponse deleteMetdata(DeleteMetadataRequest deleteMetadataRequest);
    /**
     * Request for metadata to manage tables.
     * @param tableMetadataRequest
     * Information which metadata needs.
     * @return
     * Received metadata.
     */
    TableMetadataResponse tableMetdata(TableMetadataRequest tableMetadataRequest);
}

public class RegisterRequest {
}

public class RegisterResponse {
    public ErrorEnum error;
}

public class InsertMetadataRequest {
    public int[] rowId;
    public String table;
}

public class InsertMetadataResponse {
    public String[] nodes;
    public ErrorEnum error;
}

public class SelectMetadataRequest {
    public int rowId;
    public String table;
}

public class SelectMetadataResponse {
    public HashMap<String, Integer[]> whichNodeHaveWhichRow;
    public ErrorEnum error;
}

public class UpdateMetadataRequest {
    public int rowId;
    public String table;
}

public class UpdateMetadataResponse {
    public String[] nodes;
    public ErrorEnum error;
}

public class DeleteMetadataRequest {
    public int rowId;
    public String table;
}

public class DeleteMetadataResponse {
    public String[] nodes;
    public ErrorEnum error;
}

public class TableMetadataRequest {
    public OperationEnum operation;
    public String column;
    public String table;
}

public class TableMetadataResponse {
    public ErrorEnum error;
}

/**
 * Node to Node communication interface
 */
public interface NodeNodeInterface {
    /**
     * Execute insert query on another Node.
     * @param insertDataRequest
     * Data for executing request.
     * @return
     * If executing query was successful.
     */
    InsertDataResponse insertData(InsertDataRequest insertDataRequest);
    /**
     * Execute select query on another Node.
     * @param selectDataRequest
     * Data for executing request.
     * @return
     * If executing query was successful.
     */
    SelectDataResponse selectMetdata(SelectDataRequest selectDataRequest);
    /**
     * Execute update query on another Node.
     * @param updateDataRequest
     * Data for executing request.
     * @return
     * If executing query was successful.
     */
    UpdateDataResponse updateMetdata(UpdateDataRequest updateDataRequest);
    /**
     * Execute delete query on another Node.
     * @param deleteDataRequest
     * Data for executing request.
     * @return
     * If executing query was successful.
     */
    DeleteDataResponse deleteMetdata(DeleteDataRequest deleteDataRequest);
    /**
     * Manage tables on another Node.
     * @param tableDataRequest
     * Data for executing request.
     * @return
     * If executing query was successful.
     */
    TableDataResponse tableMetdata(TableDataRequest tableDataRequest);
}

public class InsertDataRequest {
    public Record[] data;
    public String table;
}

public class InsertDataResponse {
    public ErrorEnum error;
}

public class SelectDataRequest {
    public String table;
}

public class SelectDataResponse {
    public Record[] data;
    public ErrorEnum error;
}

public class UpdateDataRequest {
    public int rowId;
    public String table;
}

public class UpdateDataResponse {
    public ErrorEnum error;
}

public class DeleteDataRequest {
    public int rowId;
    public String table;
}

public class DeleteDataResponse {
    public ErrorEnum error;
}

public class TableDataRequest {
    public OperationEnum operation;
    public String column;
    public String table;
}

public class TableDataResponse {
    public ErrorEnum error;
}
```