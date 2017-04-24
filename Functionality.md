Below is the expected functionality of this project when every thing is setup properly as discussed in the earlier pages.

1. When the application where the jar is added as a dependency is instantiated, the jar makes the call to the micro service catalog to see if an entry by the same title is already present.

2. If an entry is not found, it reads the ``` title, description, contact email, server port(If provided)```, constructs ``` URL ``` and adds a new entry in the Catalog.

3. If an entry is found, it then checks if the current hosted URL is already present in the retrieved list of URLs.


