## Table of Contents

1. [Java Formatter](#user-interface)
2. [Machine Environment](#machine-environment)
3. [MySql Setup](#mysql-setup)

# Java Formatter

This is the default formatter for development with java. This can be imported into either VsCode or Eclipse to format the code to a common standard. It can be downloaded [here](https://github.com/hydroponics-system/documentation/blob/master/java/formatter.xml) from this repo.

## VsCode

In vscode you have to set the import threshold for static imports. It will also help to set format on save in the settings.json.

```json
  "[java]": {
    "editor.codeActionsOnSave": {
      "source.fixAll.tslint": true,
      "source.organizeImports": true
    },
    "editor.formatOnSave": true,
    "editor.defaultFormatter": "redhat.java"
  },
  "java.format.settings.url": ".../java-formatter.xml",
```

The following extensions in vscode are a good start for developing a spring boot project. They will help you run the project, debug, and provide code help when developing.

- [Gradle Extension Pack](https://marketplace.visualstudio.com/items?itemName=richardwillis.vscode-gradle-extension-pack)
- [Spring Boot Extension Pack](https://marketplace.visualstudio.com/items?itemName=Pivotal.vscode-boot-dev-pack)
- [Extension Pack for Java](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-pack)

# Machine Environment

The dependency your machine needs in order to run this project is java. If you have java 11 or higher than you can run this project. If you do not have java installed, you can download the latest version [here](https://www.oracle.com/java/technologies/downloads/).

- Once you have a java jdk installed on your machine you will need to set a environment variable so VsCode can use it to build the project. You will go to your systems environment variables, then to `System Variables` and click `New`.
- Once you are there, you should have a pop that asks to insert a `Variable Name` and `Variable Value`. You will want the name to be `JAVA_HOME` and the value to be the path to your jdk. For example if you have a java 14 installed, you will want the path to look like this `C:\Program Files\Java\jdk-14.0.1`. Once you have that set you can restart VsCode or eclipse and it will have the new environment variable set.

# MySql Setup

This project depends heavily on mysql. Therefore in order to get started you will need to download [MySql Workbench](https://dev.mysql.com/downloads/workbench/). This is just an ide to see mysql databases and tables visually. You will also need to have a personal server that can be used for local development. Therefore you can download [MySql Server](https://dev.mysql.com/downloads/windows/installer/8.0.html) to get a local host setup on your machine.

- Once you have mysql workbench and mysql server setup on your machine you can go into mysql workbench and create a new connection by hitting the `+` (plus) sign. To connect your localhost you will want to set the following:

  ```
  HostName: localhost
  Port: 3306 (default - unless changes)
  Username: root (default - unless changes)
  ```

- Once you have that all filled in you can go ahead and click `Test Connection` in the bottom right of the window. You should get a prompt to enter in your password. This is the password you set when creating your local mysql server instance. Once that is complete, you can hit the `Store in Vault` check box so you don't have to re-enter your password each time you connect.

# Hydro API Microservice Setup

The Hydro API Microservice is the core functionality of the project when it comes to getting and storing information. This project uses default as the language and builds it's endpoints through a framework called [Spring Boot](https://spring.io/projects/spring-boot/). This program deals with doing all the authentication, data retrieval, and data storage for the hydroponics system.

## Getting Started

- The first thing you will want to do is pull down the repository so you can have it on your local machine. This command can be copied exactly like below:

  ```sh
  $ git clone https://github.com/hydroponics-system/hydro-api-microservice.git
  ```

- The next thing you will want to do is open the project with either VsCode or eclipse (It does not matter which one). Once the project is open you will want to open the folder where you cloned the repo and open it. By default, VsCode and Eclipse will build the project and download your dependencies, but just to be safe you can do a gradle refresh to confirm they are downloaded.

  - VsCode: Navigate to the build.gradle -> Right Click in the file -> Click `Reload Project`
  - Eclipse: Right click the project -> Click on `Gradle` -> Click `Refresh Gradle Project`

- Once that is complete you are all setup! You have the project cloned and correct dependencies pulled down to develop. The next steps is showing how to bootrun the project and run unit test locally.

## Running Project Locally

This is a key feature into developing on this project. To run the project locally, you can either use the command line with gradle or run it through the IDE of Vscode and Eclipse. In order to get the project running first, there are some configurations that will need set in order for the project to fully start.

### Project Config

The spring boot project uses a resource configuration in order to inject needed values into the project to be used. The location of these resources are `./src/main/resources/config`. You will find a file named `application-local.template.yml` and `application.yml`. For local development you will want to copy and paste the local template file and rename it to `application-local.yml`. You will see a structure like the following inside:

```yml
server:
  port: 8000

spring:
  datasource:
    username: root
    password:
    url: jdbc:mysql://localhost:3306

security:
  allowed:
    domains: "*"
  signing-key: "local-key"
```

- The main fields to be concered with are the datasource `username`, `password`, and `url`. These fields will be replaced with the credentials and information set when you created your mysql server through the [MySql Setup](#mysql-setup) step above. For example if you set your username and password to be `root` and `password123!`, and you decided to put it on port `3310`. The datasource configuration section would like like this:

  ```yml
  spring:
    datasource:
      username: root
      password: password123!
      url: jdbc:mysql://localhost:3310
  ```

### Boot Running the Project

- You can run the project either through vscode or command line. To run the project through command line you can use the following command inside the root of the project:

  ```sh
  $ ./gradlew bootrun
  ```

- With VsCode you can go to the elephant labeled `gradle` on the left side bar. You will then want to click on `Tasks` > `application` > `bootRun`. This will do the same thing and run a local serve through vscode.

Both of these ways will serve a local instance of the project on the port `8000`. You can then call this API through an application called [Postman](https://www.postman.com/downloads/). This is just a service that consumes restful apis.

- To view a list of the API's that are avaiable, you can run the boot run and go to the link `localhost:8000/swagger-ui/index.html`. To view the production swagger you can follow this link [here](https://hydro-api-microservice.herokuapp.com/swagger-ui/index.html).

## Running Junit Test

Junit is a framework used for testing code and functionality of a project. Currently this project is using junit5 more information can be found [here](https://junit.org/junit5/docs/current/user-guide/) about further information and functionality of the framework. The test are setup in a similar way of that of running a bootrun on the project. There is a config at the location of `./src/test/resources/config` which looks very similar to the other config:

```yml
spring:
  datasource:
    username: root
    password:
    url: jdbc:mysql://localhost:3306

security:
  allowed:
    domains: "*"
  signing-key: "test-local-key"
```

- Again you will want to replace the `username`, `password`, and `url` with your sql server you want to use. Once you have replaced those values you can run the junit test through vscode with the `flask` icon on the left sidebar.
- You can also run the test through command line by using the command:
  ```
  $ ./gradlew test
  ```
- This test will be run against your database that was set in the url. It will create test schemas in order to test the daos, which is why a database is needed in order to confirm it is inserting and getting data correctly.
