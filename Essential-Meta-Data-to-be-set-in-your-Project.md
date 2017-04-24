This project is meant for a Spring Boot application, since self register requires certain Meta Data for it to be able to register the service in the catalog. All the below flags should be entered in ```application.properties``` file


### Required Flags:

Title of the Micro service:

    spring.application.title

Description of the Micro Service:

    spring.application.description

Contact Email for the Developer/Admin of the Micro Service:

    spring.application.contactemail

If any of the above values are not present in the ```application.properties``` file the jar file throws an Error essentially halting the service from starting.

### Other Flags:

Server Port

    server.port

In order to be able to construct a valid reachable URL, the jar also reads the ```server.port``` flag from the ```application.properties``` file. If not provided, it assumes the port to be ```8080```.