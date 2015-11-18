# SLF4j & Log4j

Simple Logging Facade for Java ([SLF4j](http://www.slf4j.org/)) provides a Java logging API (a simple facade). The underlying logging implementation is determined at runtime, we are going to use [Log4j](http://logging.apache.org/log4j/2.x/), widely used in many projects.

## Adding SLF4j & Log4j to the Maven Project 

To add them to our project we have to add two dependencies:

- One for the SLF4j API:

```xml
<dependency>
	<groupId>org.slf4j</groupId>
	<artifactId>slf4j-api</artifactId>
	<version>1.7.13</version>
</dependency>
```

- Another for the implementation, Log4j in our case:

```xml
<dependency>
	<groupId>org.slf4j</groupId>
	<artifactId>slf4j-log4j12</artifactId>
	<version>1.7.13</version>
</dependency>
```

## Using SLF4j

The configuration of the logger is in `src/main/resources/log4j.properties` (This file must be added to the classpath). An example of this file can be:

```
# INFO and above levels to console
# DEBUG and above to file

# Root logger option
log4j.rootLogger=DEBUG, file, stdout
log4j.appender.stdout.Threshold=INFO

# Direct log messages to stdout
log4j.appender.stdout=org.apache.log4j.ConsoleAppender
log4j.appender.stdout.Target=System.out
log4j.appender.stdout.layout=org.apache.log4j.PatternLayout
log4j.appender.stdout.layout.ConversionPattern=%-5p (%F:%L) %m%n

# Direct log messages to a log file
log4j.appender.file=org.apache.log4j.RollingFileAppender
log4j.appender.file.File=src/main/resources/log4.log
log4j.appender.file.MaxFileSize=10MB
log4j.appender.file.layout=org.apache.log4j.PatternLayout
log4j.appender.file.layout.ConversionPattern=%d{HH:mm:ss}> %-5p (%F:%L): %m%n
log4j.appender.file.Append=false
```

[+ More examples](http://www.mkyong.com/logging/log4j-log4j-properties-examples/)

To use it in our classes we need to get an intance of the logger. This is done  via the LoggerFactory.

```java
private static final Logger logger = LoggerFactory.getLogger(MyClass.class);
```

We have five levels of logging messages:

| Level   | Description                                                       |
|---------|-------------------------------------------------------------------|
| ERROR   | Runtime errors or unexpected conditions.                          |
| WARNING | Warning messages.                                                 |
| INFO    | Interesting runtime events (startup/shutdown). Be conservative and keep to a minimum.                                                                 |
| DEBUG | Detailed information on the flow through the system.                |
| TRACE | More detailed information.                                          |

An example of use:

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

public class MyClass {

	private static final Logger logger = LoggerFactory.getLogger(MyClass.class);

	public static void main(String[] args) {
		logger.trace("Hello World");
		logger.debug("Hello World");
		logger.info("Hello World");
		logger.warn("Hello World");
		logger.error("Hello World");
	}
}
```