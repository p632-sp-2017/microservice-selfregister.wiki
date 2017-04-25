Below is the expected functionality of this project when every thing is setup properly as discussed in the earlier pages.

#### When the application where the jar is added as a dependency is instantiated:

1. The jar makes the call to the micro service catalog to see if an entry by the same title is already present.

2. If an entry is not found, it reads the ``` title, description, contact email, server port(If provided)```, constructs ``` URL ``` and adds a new entry in the Catalog.

3. If an entry is found, it then checks if the current hosted URL is already present in the retrieved list of URLs.

    1) If the URL is already present in the list, no further operation is performed. 
    
    2) If the URL is not present, then the current URL is added to the already existing list of URLs and the entry is updated in the catalog database.

![Register](https://www.dropbox.com/s/t9ibymrxnpzemnu/Register.png?raw=1)

#### When the application where the jar is added as a dependency is terminated:

1. The jar makes the call to the microservice to get the latest list of URLs for the title. 

2. From the retrieved list, the Current URL is removed and checks if there are any other instances where this service is hosted.

    1) If there are other instances (URL list is not empty), the entry is updated in the catalog with out the current URL.

    2) If there are no other instances (URL list is empty), the entry is deleted altogether.

![https://www.dropbox.com/s/8wgx9u4jms757kd/DeRegister.png?raw=1](De-Register)