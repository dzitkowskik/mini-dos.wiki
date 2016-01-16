# Unit test (On InteliJ Idea)
- We open class, which we want to test.
- Set cursor on name of class.
- Click Alt + Enter:

![](https://raw.githubusercontent.com/dzitkowskik/mini-dos/master/docs/img/unitTest1.png)

- Click "Create test" and choose what you want (we use JUnit 4):

![](https://raw.githubusercontent.com/dzitkowskik/mini-dos/master/docs/img/unitTest2.png)

- Of course select test dir:

![](https://raw.githubusercontent.com/dzitkowskik/mini-dos/master/docs/img/unitTest3.png)

- Ok, you have a class test:

![](https://raw.githubusercontent.com/dzitkowskik/mini-dos/master/docs/img/unitTest4.png)

- Add some example code:
```java
@Test
    public void testExecuteSQL() throws Exception {
        int x = 5;
        assertEquals("X should be 5.", 5, x);
        // or without message:
        assertEquals(5, x);
    }
```
If you copy this code, Idea should asked you, if you want to add _junit.framework.Assert.assertEquals_.
Yes, you want to add this.
If not, add it:
```java
import static junit.framework.Assert.assertEquals;
```

## Unit test with Mockito
[Mockito](http://mockito.org/) is library for mocking, stubbing etc.
We use Mockito f.e. for mocking interface. 

It very simple to use:
```java
        MyInterface myMockInstance = mock(MyInterface.class);
        ...
        when(myMockInstance.method(paramsConditions))
                .thenReturn(new SomeResult(1, 2, "3"));
```
For example, testing register on Master with mocked Node:
```java
...
import static org.mockito.Mockito.*;

public class MasterRegisterWithMockitoTest {
    private Master master;
    private MasterNodeInterface node;

    @org.junit.Before
    public void setUp() throws Exception {
        master = new Master();
        node = mock(MasterNodeInterface.class);
    }

    @Test
    public void testRegisterOneNode() throws InterruptedException, RemoteException {
        when(node.checkStatus(any(CheckStatusRequest.class)))
                .thenReturn(new CheckStatusResponse(0, 0, 0));
        when(node.createTables(any(ExecuteCreateTablesRequest.class)))
                .thenReturn(new ExecuteCreateTablesResponse(ErrorEnum.NO_ERROR));

        RegisterRequest registerRequest = new RegisterRequest(node);
        master.register(registerRequest);

        List<RegisteredNode> registeredNodes = master.nodeManager.getNodes();
        assertNotNull(registeredNodes);
        assertEquals(1, registeredNodes.size());
        assertEquals(node, registeredNodes.get(0).getInterface());
    }
}
```
You can use annotations (for init mocks):
```java
...
import org.junit.runner.RunWith;
import org.mockito.Mock;
import org.mockito.runners.MockitoJUnitRunner;

@RunWith(MockitoJUnitRunner.class)
public class MasterRegisterWithMockitoTest {
    private Master master;
    @Mock
    private MasterNodeInterface node;

    @org.junit.Before
    public void setUp() throws Exception {
        master = new Master();
    }
    @Test
    public void testRegisterOneNode() throws InterruptedException, RemoteException {
        when(node.checkStatus(any(CheckStatusRequest.class)))
                .thenReturn(new CheckStatusResponse(0, 0, 0));
        when(node.createTables(any(ExecuteCreateTablesRequest.class)))
                .thenReturn(new ExecuteCreateTablesResponse(ErrorEnum.NO_ERROR));
        ...
```

# Integration Testing
First read: [Our test docs](https://github.com/dzitkowskik/mini-dos/wiki/Test-Documentation).
## DockerRunner
You should remember that we run each of instance of application in Docker's containers. 

We have class for that:
```java
DockerRunner dockerRunner = DockerRunner.getInstance();
```
Yes, it is singleton. That class is responsible for running Docker's containers, configure them network, running methods inside containers and pass params to them. For example, run default Master (main method):
```java
dockerRunner.runMasterInDocker("Master");
TestsHelper.Sleep(5);
```
Param "Master" will be write on begin of each line of logs. That's useful for few Nodes:
```java
DockerThread thread2 = dockerRunner.runNodeInDocker("Node #1");
DockerThread thread3 = dockerRunner.runNodeInDocker("Node #2");
```
Run*InDocker() returns instance of DockerThread class. Benefits:
 - we can check exit value (that can fail test in 'main thread', when test fail in Docker's container):
```java
assertEquals(137, thread2.exitVal);
```
 - we can wait for thread end:
```java
thread3.join();
```
 - we can wait and kill all threads and clean up Docker's containers (manually stop and remove needed - DockerRunner does that):
```java
dockerRunner.waitForThreads();
dockerRunner.stopThreads();   // clean up
```
### Network is automatically testing
DockerRunner calculate next IP for next container. Because it could be unstable, there is automatically testing for that:
```java
Client: INFO  (TestsHelper.java:87) TestIp passed. (172.17.0.18 == 172.17.0.18)   // logs
```

## Run custom test
Let's back to DockerRunner:
```java
DockerRunner dockerRunner = DockerRunner.getInstance();
// run test on Client side
DockerThread clientThread = dockerRunner.runTestInDocker
        (ClientMasterSimpleITest.class, "testBasicCommunication_Client", null, "Client");
```
Last params "Client" works same way like before "Master" - will be at begining of each line which that thread print. That code run Docker's container and inside it run method _testBasicCommunication_Client_ from _ClientMasterSimpleITest_ class. That could be:
```java
public void testBasicCommunication_Client(String[] args) throws Exception {
        logger.info("Client started");

        // DockerRunner give network configuration as command line params on default
        // Here we just read it and use to start Client
        Client client = new Client(getMasterIpFromParams(args),
                getMasterPortFromParams(args), getMyIpFromParams(args));

        // if Master is not null (this rather means everything ok)
        assertNotNull(client.master);

        // so we communicated, that's it, finish
        client.stopClient();
        logger.info("Client stopped.");
    }
```
Like we have in comment: DockerRunner pass network configuration by command line params. getMasterIpFromParams(args), getMasterPortFromParams(args) and getMyIpFromParams(args) get that configuration from args.

You can pass another information to that method. First three params are network configuration, next will be yours.

## Good practice
### Naming and path
#### **Assumptions**
**Unit test** - ./mini-dos/tests/pl/pw/.../*Test.java

**Integration** - ./mini-dos/integrationTests/pl/pw/.../*ITest.java

#### **Proposal**
When you want to test Client with communication with Master:
> testCommunicationSetUp and testCommunication_Client method in ClientMasterSimpleITest class

When you want to test Master with communication with Client with fault-tolerant:
> testCommunication{{shortNameOfScenario}}SetUp and testCommunication{{shortNameOfScenario}}_Master method in MasterClientFaultTolerantITest class


### Clean Up
That will kill all running threads with running Docker's containers and will remove that containers from memory/disk, after finished each of test in that test class.
```java
@After
public void tearDown() throws Exception {
    DockerRunner.getInstance().stopThreads();
}
```

# Run Integration Tests on your computer

Setup should be easy:
- Install Docker in 1.8.2 version.
- Change project path in _String path_ in _pl.pw.edu.mini.dos.DockerStuff.DockerRunner_ class (that dir, which has _src_ dir)
- Check if is correct path to Maven repository in _String mvnRepoPath_ (line 49) in _pl.pw.edu.mini.dos.DockerStuff.DockerRunner_ class. Default is _/home/asd/.m2/repository/_.

Run in project dir _mvn integration-test_ or run that from InteliJ.
That's it!