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

2) **Install Eclipse Neon or higher**: You can install Eclipse Luna or higher by clicking [here](http://www.eclipse.org/downloads/packages/all). This page would give you a list of all the Eclipse releases. Choose the appropriate version which you want and click on the particular version like (Neon 1, Neon 1.RC2 etc). After clicking on the particular version, it will lead you to a list of all the packages available for that version. On this page, at the right-hand column for the **Eclipse IDE for Java EE Developers**, select the version according to the type of your operating system. The page offers Windows 32, 64 bit, Mac Cocoa 64-bit and Linux 32, 64-bit packages. Clicking on the appropriate version would download the zip package for you. Unzip the downloaded package and open the folder and execute the eclipse.exe file to launch eclipse on your machine.

3) **Install Spring Tool Suite**: You can install Spring Tool Suite by clicking [here](https://spring.io/tools/sts/legacy). This page would give you a list of all the versions of the Spring Tool Suite along with installables for different operating systems as well. You can select any version of STS 3.8.2 or higher and the version for your appropriate operating system. Clicking on the appropriate version would download the zip package for you. Unzip the downloaded package and open the folder and execute the STS.exe file to launch Spring Tool Suite on your machine.

---
# **Getting Started with the Project Setup**

After downloading the required software, you now need to clone the backend repository to get the backend project. Before you proceed with cloning the repository, you need to install git in your system. You can access git from user-interface or through command line interface as well. 

Steps:-
1) Open git using the command line tool. Go to the destination folder on your computer where you want to checkout the project.

2) Type `git clone https://github.com/p632-sp-2017/microservice-selfregister.git. This command will clone the backend repository. This will download the entire repository on your destination path.

3) After cloning the entire project, you can want to launch the application normally you would in IDLE that supports the Maven project (STS/Eclipse/Intellij).

4) Build the project after importing inside the IDLE

5) Alternatively, the jar can be created using the terminal by going to the root directory of the project, and executing the following command 
```mvn package```

09) Now our project setup is complete and we would just run the backend application. Go to run from the top toolbar and select the run command. This would launch up the backend application.

---

# Setting up and running the project without Eclipse or Spring Tool Suite

1) Since the backend project is a maven project, you need to install maven first on your machine. You can install maven from [here](https://maven.apache.org/download.cgi). On this page, under the files section, you have the option of downloading maven from the link, checksum or signature. We recommend that you click on Binary zip archive file from the link column to download maven as a zip.

2) After maven is downloaded, unzip maven folder and paste the entire folder in your program files directory in C drive. It is recommended to do but not necessary. You can still unzip the maven folder and keep it in the same place where it was downloaded.

3) Now we need to setup the environment variables to let the system know the location for maven. Open the system environment variables and set the path variable to point to the location of the downloaded maven folder placed in program files. Edit the path variable and add the following line - **C:\Program Files\apache-maven-3.5.0-bin\apache-maven-3.5.0\bin**

4) Hit ok twice to make sure the changes is reflected in the environment variables.

5) Open git using the command line tool. Go to the destination folder on your computer where you want to check out the project.

6) Type **git clone https://github.com/p632-sp-2017/microservice-catalog-backend.git**. This command will clone the backend repository. This will download the entire repository on your destination path.

7) Open up the command prompt in your machine and navigate to the location where you have checked out the project.
   For example: If your project in checked in C drive then 
   **cd C:\microservice-catalog-backend**

8) type **mvn clean package**

9) type **java -jar target\mscatalog-1.0-SNAPSHOT.jar** This command would run the backend application.