## What is Gradle?

Gradle is a general-purpose build tool that can be used to build almost any type of software. It runs on the JVM and you must have a Java Development Kit (JDK) installed to use it. Gradle build is a set of tasks that will be executed to produce one or more software artifacts (classes, jars, reports, etc). 

To see how Gradle works, clone this simple Java Microservices project.
```
cd ~/workspace
git clone git@github.com:<account>/iotms
cd iotms
```

## Common Used Commands
```
./gradlew tasks
./gradlew --dry-run build
./gradlew clean build
./gradlew check
./gradlew jacocoTestReport
```

## Project Directory Structure

To list the project directory structure
```
$ tree -d
```

**Before the Build:**
```
.
├── bin
├── config
│   └── checkstyle
├── data
├── gradle
│   └── wrapper
└── src
    ├── main
    │   ├── java
    │   │   └── com
    │   │       └── openecs
    │   │           └── iotms
    │   │               └── controllers
    │   └── resources
    │       ├── static
    │       │   ├── bootstrap-4.0.0
    │       │   │   ├── css
    │       │   │   ├── fonts
    │       │   │   └── js
    │       │   ├── css
    │       │   ├── images
    │       │   └── js
    │       └── templates
    │           └── layouts
    └── test
        └── java
            └── com
                └── openecs
                    └── iotms
```

**After the Build:**
```
.
├── bin
├── build
│   ├── classes
│   │   └── java
│   │       ├── main
│   │       │   └── com
│   │       │       └── openecs
│   │       │           └── iotms
│   │       │               └── controllers
│   │       └── test
│   │           └── com
│   │               └── openecs
│   │                   └── iotms
│   ├── generated
│   │   └── sources
│   │       └── annotationProcessor
│   │           └── java
│   │               ├── main
│   │               └── test
│   ├── jacoco
│   ├── libs
│   ├── reports
│   │   ├── checkstyle
│   │   ├── spotbugs
│   │   └── tests
│   │       └── test
│   │           ├── classes
│   │           ├── css
│   │           ├── js
│   │           └── packages
│   ├── resources
│   │   └── main
│   │       ├── META-INF
│   │       ├── static
│   │       │   ├── bootstrap-4.0.0
│   │       │   │   ├── css
│   │       │   │   ├── fonts
│   │       │   │   └── js
│   │       │   ├── css
│   │       │   ├── images
│   │       │   └── js
│   │       └── templates
│   │           └── layouts
│   ├── test-results
│   │   └── test
│   │       └── binary
│   └── tmp
│       ├── bootJar
│       ├── compileJava
│       ├── compileTestJava
│       └── expandedArchives
│           └── org.jacoco.agent-0.8.3.jar_4b57cf550318c2dfec984d52b9993337
│               ├── META-INF
│               │   └── maven
│               │       └── org.jacoco
│               │           └── org.jacoco.agent
│               └── org
│                   └── jacoco
│                       └── agent
├── config
│   └── checkstyle
├── data
├── gradle
│   └── wrapper
└── src
    ├── main
    │   ├── java
    │   │   └── com
    │   │       └── openecs
    │   │           └── iotms
    │   │               └── controllers
    │   └── resources
    │       ├── static
    │       │   ├── bootstrap-4.0.0
    │       │   │   ├── css
    │       │   │   ├── fonts
    │       │   │   └── js
    │       │   ├── css
    │       │   ├── images
    │       │   └── js
    │       └── templates
    │           └── layouts
    └── test
        └── java
            └── com
                └── openecs
                    └── iotms
```

## Build Reports

To view the test results, bug, coding style and test coverage, explore and open the html reports in the ./build/reports directory.
