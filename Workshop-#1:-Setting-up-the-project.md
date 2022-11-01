## About 📝

---

## Review the business requirements 👀
### What we need to provide
We need to create a system for a store that provides the possibility to buy items via store website.

**Requirements:**

A customer should:
- log in via 3rd party auth provider (e.g. Google, Facebook)
- browse shop items
- add items to the shopping cart
- make an order
- pay for the order


### How we will achieve it
This is a sample system architecture that we will implement to fulfill the mentioned business requirements:
[TBD: PlantUML diagram here]

---

## Setting up the environment 🛠
Before we start, we need to have several tools installed on our machines.

### Intellij IDEA
Official page:
https://www.jetbrains.com/idea/

Download:
https://www.jetbrains.com/idea/download

Free Educational Licence (for students):
https://www.jetbrains.com/community/education/#students


### Java

#### MacOS
You can install Java using `brew` ([official page](https://brew.sh/)):
```bash
brew install openjdk
```
```bash
brew install openjdk@17
```

#### Windows
1. Download OpenJDK from the official page: https://jdk.java.net
    - Java 19: https://jdk.java.net/19
    - Java 17: https://jdk.java.net/archive/
2. Extract ZIP to `Program Files/Java` directory
3. Set up the environment variables:
    - Go to `This PC` > `Advanced System Settings` > `Advanced` tab > `Environment variables`
    - Add OpenJDK `/bin` directory path to `Path` environment variable
    - Add `JAVA_HOME` environment variable that points to OpenJDK home directory

#### Linux
1. Download OpenJDK from the official page: https://jdk.java.net
    - Java 19: https://jdk.java.net/19
    - Java 17: https://jdk.java.net/archive/
2. Extract `tar.gz` file using command: `tar -xvf <openjdk_tar_gz_file>`
3. Move the extracted directory using command: `sudo mv <extracted_directory> /opt/`
4. Update environment variables via `~/.bashrc` file by adding the following lines at the end of the file:
```bash
export JAVA_HOME=/opt/<extracted_directory>
export PATH=$PATH:$JAVA_HOME/bin
```

### Git

#### MacOS
You can install Git on MacOS using `brew`:
```bash
brew install git
```

#### Windows
You can install Git on Windows using an installer from official page: https://git-scm.com/download/win

#### Linux (Debian/Ubuntu)
You can install Git on Debian/Ubuntu using `apt`:
```bash
sudo apt-get install git-all
```

### Gradle

#### MacOS
You can install Gradle using `brew`:
```bash
brew install gradle
```

#### Windows & Linux
You can install Gradle manually by following the guide from official page: https://gradle.org/install/

---

## Learn Gradle 🐘

### What Gradle is
Based on the information found on the official page, Gradle is a tool designed to be flexible enough to build almost any type of software including Java applications.

Really nice overview of Gradle can be found on the [official site](https://docs.gradle.org/current/userguide/what_is_gradle.html)

### Review Gradle-related files
Gradle project consists of two files that are responsible for configuration: `settings.gradle` and `build.gradle`. Optionally, it can also include the `buildSrc` directory that consists of shared configuration if we have multiple subprojects build.

Sample `settings.gradle` file:
```gradle
rootProject.name = 'gradle-sandbox'
include('app-one', 'app-two', 'app-three')
```

Sample `build.gradle` file:
```gradle
plugins {
    id 'java'
}

dependencies {
    implementation 'org.apache.commons:commons-lang3:3.12.0'
    implementation project(':libraries:library-one')
}

application {
    mainClass = 'io.mzlnk.projectignythe.appone.Application' 
}
```

### Gradle plugins
Gradle plugins are used to provide out-of-the-box useful configuration to our projects (e.g. running tests with JUnit or Spock). We can use external 3rd party plugins found on the Maven central repository or create our own under `buildSrc` directory.

Sample custom plugin:
```gradle
plugins {
    id 'java' 
}

repositories {
    mavenCentral() 
}

dependencies {
    testImplementation 'org.junit.jupiter:junit-jupiter:5.8.2' 
}

tasks.named('test') {
    useJUnitPlatform() 
}
```

### Gradle tasks
Gradle is a task-based build tool. It means that we are creating or using tasks in our project that are run in proper order to achieve the expected result (e.g. build the executable JAR). 

### Gradle subprojects
Gradle supports nested subprojects so it is possible to create a mono repo with several applications configured under one Gradle project.

You can find more information about multi-project build on the [official site](https://docs.gradle.org/current/userguide/multi_project_builds.html)

---

## Setting up the project 📦

### Create the first application with Spring Boot
You can easily create a Spring Boot application in two ways: using Spring Initializr website or creating a project via IDE (IntelliJ IDEA Ultimate only).

#### Spring Initializr
You can create a Spring Boot application and configure all necessary dependencies using [Spring Initializr site](https://start.spring.io/). Just navigate to the page, enter all necessary information and download the generated ZIP file with the project template that can be open in the IDE.

#### IntelliJ IDEA Ultimate
If you have IntelliJ IDEA Ultimate (available for Educational License) - you can create the same project template as done via Spring Initializr by native wizard in the IDE itself.

To do so:
1. Navigate to `File` tab
2. Click `New` > `Project...`
3. Choose `Spring Initializr` from `Generators` tab located on the right side of the opened wizard.

### Create the rest components

In our case, we need to create the following Gradle subprojects for the components:
- `shop-service`
- `payment-service`
- `auth-service`

---

## First steps with Spring Boot 🍀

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

## Building first REST API with Spring Boot ☑️
First of all, we will provide an implementation for `shop-service`.

### Create project structure
In the beginning let's create a project structure. We will follow the domain-like approach, so the package structure will look like the following one:
```
io
∟ mzlnk
  ∟ projectignythe
    ∟ shop
      ∟ api
      ∟ application
      ∟ common
      ∟ domain
```

### Create domain objects
In the next step, let's define some domain objects that will be used in our service.
```java
public record Item(UUID id, String name, String description, BigDecimal price) {
}
```
```java 
public record ItemStock(ShopItem item, int amount) {
}
```

### Create service layer
Now, we will create our first component that will be responsible for managing our shop items.
```java
public class ItemStorage {

    private final ItemRepository itemRepository;
   
    ItemStorage(ItemRepository itemRepository) {
        this.itemRepository = itemRepository;
    }
    
    
```

```java
interface ItemRepository {

}
```

```java
class StubItemRepository implements ItemRepository {

}
```

```java
@Configuration
class ItemModule {

    @Profile("local")
    ItemRepository stubItemRepository() {
        return new StubItemRepository();
    }

    ItemStorage itemStorage(ItemRepository itemRepository) {
        return new ItemStorage(itemRepository);
    }
}
```

### Create API layer
Once we have the service layer set up, we can expose some REST endpoints by providing proper controller implementation.
```java
@RestController
@RequestMapping(value = "/v1/items")
class ItemController {
   
    private final ItemStorage itemStorage;
    
    ItemController(ItemStorage itemStorage) {
        this.itemStorage = itemStorage;
    }

    @GetMapping
    public ResponseEntity<List<ItemDetails>> list() {
    }
    
    @GetMapping("/{id}")
    public ResponseEntity<ItemDetails> get(@PathVariable UUID id) {
    }

    @PostMapping
    public ResponseEntity<ItemDetails> create(@ResponseBody CreateItemRequest createRequest) {
    }

    @PutMapping
    public ResponseEntity<ItemDetails> update(@ResponseBody UpdateItemRequest updateRequest) {
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable UUID id) {
    }
```

### Running the application
