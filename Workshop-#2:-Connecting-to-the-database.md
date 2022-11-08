## About 📝
Workshop #2 is about revising the Spring basics from previous workshop and learning the rest of core functionalities that will help understand how to design and develop applications based on this framework. The second part of the workshop is related to providing persistence support via connecting to the database using Spring Data JPA. Therefore, you can find here topics such as:
- Spring Boot basics
- Spring Data JPA
- H2 database
- CRUD
- REST API


## Source code 🗃

You can find the source code that represents the status of the project after this workshop - TBA

---

## Recollect Spring basics 🍀

_If you are already familiar with the Dependency Injection and Inversion of Control concept and how it is implemented in Spring - you can skip this part 😉

### What Spring Boot is

Based on the [official site](https://spring.io/projects/spring-boot), Spring Boot is a framework that allows you to easily create stand-alone, production-grade Spring based app that you can "just run" without any additional code setup. Spring Boot provides a default configuration for different areas such as database management, REST API exposure, observability, etc. via so-called starters that can be added to our project via project dependencies. Therefore it makes web applications development really fast.

### How Spring works
#### Application context and beans
Based on the definition that can be found on the [official documentation site](https://docs.spring.io/spring-framework/docs/current/reference/html/core.html#beans-introduction):
> In Spring, the objects that form the backbone of your application and that are managed by the Spring IoC container are called beans. A bean is an object that is instantiated, assembled, and managed by a Spring IoC container. Otherwise, a bean is simply one of many objects in your application. Beans, and the dependencies among them, are reflected in the configuration metadata used by a container.

In other words, Spring provides us a container (called Spring IoC container) where we can define our components (like controllers, repositories, services, etc.) and dependencies between them without worrying about object instantiation and implementing connection structure - Spring does it for us.


#### Dependency Injection
Dependency injection is a design pattern in which a component receives other components that it depends on - it does not create them itself but only defines the proper dependencies. 

Example without DI:
```java
public class PaymentService {
    
    private final PaymentProvider paymentProvider = new CreditCardPaymentProvider();
    
    public PaymentService() {
    }

}
```

Example with DI:
```java
public class PaymentService {
    
    private final PaymentProvider paymentProvider;
    
    public PaymentService(PaymentProvider paymentProvider) {
        this.paymentProvider = paymentProvider;
    }

}
```

#### Inversion of Control
Inversion of Control is the design pattern where some external sources (e.g. Spring container, framework, service) have control of creating and injecting object instances instead of us. Therefore, we can say that the control flow of the program is inverted.

How IoC works in Spring:
```java
@Component
public class PaymentService {

    // ...

}
```

```java
@Configuration
public class PaymentModule {

    @Bean
    public PaymentService paymentService() {
        return new PaymentService();
    }

}
```

---

### Let's dig into Spring core functionalities

We know what are core principles of how Spring framework works now - so let's explore other core functionalities that are used mostly in every Spring application.

#### More about dependency injection

Spring offers several ways how we can inject dependencies between our components. However, the most preferred option is to use injecting via constructor because it provides the most flexibility and makes our domain components framework-independent.

**Injecting via constructor**
```java
@Component
public class PaymentService {
    
    private final PaymentProvider paymentProvider;
    
    public PaymentService(PaymentProvider paymentProvider) {
        this.paymentProvider = paymentProvider;
    }

}
```

**Injecting via field**
```java
@Component
public class PaymentService {
    
    @Autowired
    private PaymentProvider paymentProvider;

}
```

**Injecting via setter**
```java
@Component
public class PaymentService {
    
    private PaymentProvider paymentProvider;

    @Autowired
    public void setPaymentProvider(PaymentProvider paymentProvider) {
        this.paymentProvider = paymentProvider;
    }

}
```

#### Useful Spring annotations

`@Component`
This annotation is used to mark class as a Spring component. In other words, we are telling Spring that it should create object of this class during application startup and put it in Spring IoC container as a bean.

Usage:
```java
@Component
public class ItemStorage {

    private final ItemRepository itemRepository;

    public ItemStorage(ItemRepository itemRepository) {
        this.itemRepository = itemRepository;
    }

}
```

@Service

@RestController

@RequestMapping

@Configuration


#### Spring profiles

#### Configuration properties

---

### Spring Data JPA

#### What ORM stands for?

#### What Hibernate is

#### Spring Data JPA vs Hibernate

#### Entity

@Column

@Id

@GeneratedValue

@Enumerated

#### Relationships in databases

One to one

One to many

Many to one

Many to many

#### Repositories

JpaRepository

CrudRepository


---

### Let's write some code

#### What we want to achieve

[db scheme]

#### Gradle dependencies

#### Persistence layer for shop items

#### Domain layer for stock

#### Connecting everything together

#### Running application

Access H2 database via UI

Access H2 database via IntelliJ IDEA