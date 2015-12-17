# Unit test (On InteliJ Idea)
1. We open class, which we want to test.
2. Set cursor on name of class.
3. Click Alt + Enter:

![](https://raw.githubusercontent.com/dzitkowskik/mini-dos/master/docs/img/unitTest1.png)

4. Click "Create test" and choose what you want (we use JUnit 4):

![](https://raw.githubusercontent.com/dzitkowskik/mini-dos/master/docs/img/unitTest2.png)

5. Of course select test dir:

![](https://raw.githubusercontent.com/dzitkowskik/mini-dos/master/docs/img/unitTest3.png)

6. Ok, you have a class test:

![](https://raw.githubusercontent.com/dzitkowskik/mini-dos/master/docs/img/unitTest4.png)

7. Add some example code:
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

# Integration Testing
TODO