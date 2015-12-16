# Unit test and basic integration test
We use JUnit 4 for unit test and for basic integration test. Unit test check if methods works correctly. Basic integration test check if modules in application instance connect correctly. Instance of application can be client, master or node.
Testing RMI is great. There is communication interface, which is RMI - it use like remote interface.  We create class implements that interface and just mock that method. Example:


> package pl.pw.edu.mini.dos.master;

> public class MasterNodeRegisterMock implements MasterNodeInterface {
>     private static final Logger logger = LoggerFactory.getLogger(Master.class);

>     @Override
>     public ExecuteSQLOnNodeResponse executeSQLOnNode(ExecuteSQLOnNodeRequest executeSQLOnNodeRequest) throws RemoteException {
>         logger.info("executeSQLOnNode running...");
>         return new ExecuteSQLOnNodeResponse("String result from test", ErrorEnum.NO_ERROR);
>     }

>     @Override
>     public ExecuteCreateTablesResponse createTables(ExecuteCreateTablesRequest executeCreateTablesRequest) throws RemoteException {
>         logger.info("createTables running...");
>         return new ExecuteCreateTablesResponse(ErrorEnum.NO_ERROR);
>     }

>     @Override
>     public CheckStatusResponse checkStatus(CheckStatusRequest checkStatusRequest) throws RemoteException {
>         logger.info("checkStatus running...");
>         return new CheckStatusResponse(0, 0, 0);
>     }
> }

And basic testing class:
> package pl.pw.edu.mini.dos.master;

> public class MasterRegisterTest {
>     Master master;
>     private MasterNodeRegisterMock node;

>     @org.junit.Before
>     public void setUp() throws Exception {
>         master = new Master();
>         node = new MasterNodeRegisterMock();
>     }

>     @Test
>     public void testRegisterOneNode() throws InterruptedException, RemoteException {
>         RegisterRequest registerRequest = new RegisterRequest(node);
>         master.register(registerRequest);

>         List<RegisteredNode> registeredNodes = master.nodeManager.getNodes();
>         assertNotNull(registeredNodes);
>         assertEquals(1, registeredNodes.size());
>         assertEquals(node, registeredNodes.get(0).getInterface());
>     }
> }

We also decided to use [Mockito](http://mockito.org/). It's basic library to mock.

# Integration test
We created integration test runner to setup integration test environment. It runs Docker's container per instance of application. It gives independent environment for each instance. We need that, because application instance works on database and on file and use network. 

When environment is ready, integration test runner run specify application instance on each container. It can run just application instance or test instance, which can simulate some behavior.
# Continuous integration
There is Travis CI on Github and we use it. Picture below show how works continuous integration on our case.
TODO: add diagram

![](https://raw.githubusercontent.com/dzitkowskik/mini-dos/master/diagram-CI.png?raw=true)

Travis build Docker image from Docker file. It get Ubuntu and install JDK 8 there. After that Travis run Maven, which builds application and run test. Maven plugin run JUnit and it run our integration test runner. In one test class we have tests for one environment type. So while testing, integration test runner can set up many different environment.
Scope
This project is base on communication. Method, which run on local machine is no difficult. That why we will create unit test with mocked communication just for communication functional and integration test without mock. 
We will have functional test for:
+ each of method from connection:
 * Client - 1 method
 * Master -> Node - 3 methods
 * Node -> Master - 6 methods
 * Node -> Node - 3 methods
+ some local methods, if it needed

For each of above points we will create few test - basic case and more advance, like fault tolerance test. This gives 26-78 tests. 
# Presentation
For presentation we will prepare few computers (more than one) with our application. We will run automatic tests to show basic functional. And then we want to show fault tolerance - for example reconnection on executing query or few computers crashed. The last test will be performance test when we run our application with big data to show how fast it is.
# Plans
We plan to use [Cucumber](https://cucumber.io/).
 
![](https://cucumber.io/images/front-page/feature.png)