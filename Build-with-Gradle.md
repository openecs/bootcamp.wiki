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
./gradlew zip

./gradlew build -t
./gradlew bootRun
```

## build.gradle
```
plugins {
	id 'groovy'
	id 'org.springframework.boot' version '2.1.4.RELEASE'
	id 'java-library'
	id 'maven-publish'
	id 'com.github.spotbugs' version '1.7.1'
	id 'checkstyle'
	id 'jacoco'
}

spotbugs {
  toolVersion = '3.1.12'
	ignoreFailures = true
}


tasks.withType(com.github.spotbugs.SpotBugsTask) {
	reports {
		xml.enabled = false
		html.enabled = true
	}
}

checkstyle {
	//http://checkstyle.sourceforge.net/
	//toolVersion '7.8.1'
	ignoreFailures = true
}

tasks.withType(Checkstyle) {
	reports {
		xml.enabled = true
		html.enabled = true
	}
}

jacoco {
  toolVersion = "0.8.3"
}

apply plugin: 'io.spring.dependency-management'

// Set the project information
group = 'com.openecs'
version = '0.3.0'
sourceCompatibility = '1.8'

repositories {
	mavenCentral()
}

// Expose the build information such as project name, version etc
springBoot {
  buildInfo()
}


dependencies {
	implementation 'org.springframework.boot:spring-boot-starter-actuator'
	implementation 'org.springframework.boot:spring-boot-starter-thymeleaf'
	implementation 'org.springframework.boot:spring-boot-starter-web'
  implementation 'org.springframework.boot:spring-boot-starter-data-jpa'

	implementation 'io.micrometer:micrometer-registry-prometheus:latest.release'
	implementation 'io.springfox:springfox-swagger2:latest.release'
	implementation 'io.springfox:springfox-swagger-ui:latest.release'	
  implementation 'com.h2database:h2'		

	// Uses for auto change detection and auto build
	runtimeOnly 'org.springframework.boot:spring-boot-devtools'

  //Json Utility Libraries
	//https://github.com/FasterXML/jackson-core
	implementation 'com.fasterxml.jackson.core:jackson-core:2.9.8'
	implementation 'com.fasterxml.jackson.core:jackson-annotations:2.9.8'
	implementation 'com.fasterxml.jackson.core:jackson-databind:2.9.8'
	implementation 'com.jayway.jsonpath:json-path:2.4.0'	

	//Spring Boot and JUnit Testing
	testImplementation 'org.springframework.boot:spring-boot-starter-test'
}

test {
	reports {
		junitXml.enabled = false
		html.enabled = true		
	}
	ignoreFailures = true              
}

// Create a zip package
task zip(type: Zip, dependsOn: 'jar') {
	from (tasks.jar.archivePath) {
		into 'lib'
	}
	from ('bin/') into 'bin'
}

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
