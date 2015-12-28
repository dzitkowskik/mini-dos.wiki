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
    @MockitoAnnotations.Mock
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
TODO