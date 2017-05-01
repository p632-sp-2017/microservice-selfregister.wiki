Welcome to the microservice-selfregister wiki!
---
# Introduction:

Microservice Catalog project provides a comprehensive list of all the microservices developed by the developers of UITS.

MicroService-Selfregister is an application that contains the auto configuration that enables a spring boot application when instantiated registers itself to the Micro service Catalog. 

This wiki page explains about the developer setup - stating all the necessary softwares required for creating the correct environment for the backend application and about how to get started with it.   

---

# Developer Setup:

To start with the Backend Application, you need the following softwares:
1) **Java 8 or higher**
2) **Eclipse Neon or higher  OR Spring tool suite (STS 3.8.2.RELEASE or higher) OR IntelliJ Idea**
3) **Maven**

To begin with:
1) **Install Java 8**: you can install Java 8 by clicking [here](https://docs.oracle.com/javase/8/docs/technotes/guides/install/install_overview.html). This would take you the oracle java page where based on your operating system, you can choose the appropriate link to install Java 8 on your local machine.

---
# **Getting Started with the Project Setup**

After downloading the required software, you now need to clone the backend repository to get the backend project. Before you proceed with cloning the repository, you need to install git in your system. You can access git from user-interface or through command line interface as well. 

Steps:-
1) Open git using the command line tool. Go to the destination folder on your computer where you want to checkout the project.

2) Type ```git clone https://github.com/p632-sp-2017/microservice-selfregister.git```. This command will clone the backend repository. This will download the entire repository on your destination path.

3) After cloning the entire project, you can want to launch the application normally you would in IDLE that supports the Maven project (STS/Eclipse/Intellij).

4) Build the project after importing inside the IDLE

5) Alternatively, the jar can be created using the terminal by going to the root directory of the project, and executing the following command 
```mvn package```

6) This will create a jar file for the self registry project.

---

# Using the jar in your project for self registry

Make sure that you are using this inside Spring Boot application as this explicitly makes use of the Spring Boot annotation functionalities.

1) Copy the jar file in the resources folder of your Spring Boot application

2) Add the following lines in `pom.xml` to add the jar file as a dependency to your project.

```
    <dependency>
        <groupId>edu.iu.uits</groupId>
        <artifactId>selfregistry</artifactId>
        <version>1.0-SNAPSHOT</version>
        <scope>system</scope>
        <systemPath>${project.basedir}/src/main/resources/selfregistry-1.0-SNAPSHOT.jar</systemPath>
    </dependency>
```

3) Run your application, the registration should work.

---

### [Essential Meta Data](https://github.com/p632-sp-2017/microservice-selfregister/wiki/Essential-Meta-Data-to-be-set-in-your-Project)

### [Functionality](https://github.com/p632-sp-2017/microservice-selfregister/wiki/Functionality)


