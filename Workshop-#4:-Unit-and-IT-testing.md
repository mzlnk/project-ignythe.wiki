## About 📝
Workshop #3 is about testing our application including the REST API we exposed. Therefore, you can find here topics such as:
- Groovy language for writing tests
- Spock test framework
- unit, integration and end-to-end testing
- mocking
- API testing in Spring

This workshop 


## Source code 🗃

You can find the source code that represents the status of the project after this workshop - TBA

---

## Testing application

### Unit tests

Unit test is a type of software test where a single part of the software is verified. The purpose is to validate that each unit of the software code performs as expected. Unit tests are written by developers during the coding phase and exist along with the application code (e.g. in the separate `test` package, etc.). Such tests isolate the particular section of code and verify its correctness. Therefore, it is much easier to build stable applications from such tested components knowing that these parts themselves are working properly.

### Integration tests

Integration tests (also: IT tests) verify the correctness of integration between components (that are already fully tested with unit tests). Therefore, they focus on checking if there is proper communication between them, if they are not clashing together, etc. They are also slower than unit tests because usually they need to have some application context brought up (e.g. Spring context), etc.

### End-to-end tests

End-to-end tests (also: E2E tests) focus on verifying the full application workflow - from the beginning to the end. They are much heavier than integration or unit tests because they can cover several services that are communicating with each other to implement some flow.

### Performance tests

Performance tests (also: load tests) focus on verifying if the developed application works properly under high traffic, for example. Therefore, such tests can generate fake traffic (e.g. in form of HTTP requests made to the API) and check if the application responds correctly and fast enough.

### More and more tests...

There are also other types of testing you can provide during designing the application. However, the tests mentioned above are the most common ones which you can find in almost every project.

More about different types of tests:
https://www.geeksforgeeks.org/types-software-testing/

---

## Groovy

According to the [official site](https://groovy-lang.org/), Groovy is a powerful, optionally typed and dynamic language, with static-typing and static compilation capabilities, for the Java platform aimed at improving developer productivity thanks to a concise, familiar and easy to learn syntax. It integrates smoothly with any Java program, and immediately delivers to your application powerful features, including scripting capabilities, Domain-Specific Language authoring, runtime and compile-time meta-programming and functional programming

### Why is it perfect for testing?

Groovy provides some features that make writing tests much easier and quicker.

#### Default imports

Default imports are the imports that Groovy language provides by default. The below ones are added automatically:
- `import java.lang.*`
- `import java.util.*`
- `import java.io.*`
- `import java.net.*`
- `import groovy.lang.*`
- `import groovy.util.*`
- `import java.math.BigInteger`
- `import java.math.BigDecimal`

#### No semicolons required

Semicolons at the end of the line can be omitted in Groovy, if the line contains only a single statement.

The 
```groovy
void foo() {
    int a = 1
    int b = 2
    setC(a + b)
}
```

#### Auto-generated getters and setters

#### Support for collections

#### GStrings

#### Safe navigation operator

### Writing tests with Groovy

Groovy is perfect for writing tests in your application thanks to its syntax and the features it provides. However, these are only words - so let's compare the sample test written in Java using JUnit5 and the same one but in Groovy using Spock (more about Spock in the next chapter).

Let's assume we have a sample component that verifies if a number is positive.
```java
public class NumberUtils {

    public static boolean isPositive(int number) {
        return number > 0;
    }
}
```

The test for the `isPositive(int number)` method written in Java using JUnit5:
```java
public class NumberUtilsTest {

    @Test
    void testIsPositive() {
        assertFalse(NumberUtils.isPositive(-1));
        assertFalse(NumberUtils.isPositive(0));
        assertTrue(NumberUtils.isPositive(5));
    }

}
```

The same test but written in Groovy using Spock:
```groovy
class NumerUtilsSpec extends Specification {

    void "should test if number is positive"() {
        expect:
        NumberUtils.isPositive(number) == expectedResult

        where:
        number || expectedResult
        -1     || false
        0      || false
        5      || true
    }

}
```

### Documentation

You can find more information in the official documentation that can be found here:

https://docs.groovy-lang.org/next/html/documentation/

---

## Spock

### Sample test in Spock

### Key features

#### Fixture methods

#### Blocks

#### Implicit assertions 

#### Mocking

#### Data pipes

#### Datatables

### Documentation

---

## Let's write some tests

### Setup

### Unit tests

### Integration tests

