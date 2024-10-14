The user backend is split into two major parts. The API and the database.

# API
The user backend contains a RESTful API that the frontend can interface with. The main responsibility for this API is authentication and authorization. 
## Structure
The user API is a Java Spring Boot application that can be built with Maven. Maven is being used as a build tool due to its simplicity, all the dependencies are tracked in the ``pom.xml`` file and can be installed by running ``mvn install``.

> Java 21 is used as SDK since it is a LTS release 

The API follows a controller - service - repository pattern to keep the code clean and organized. Database queries / methods can be found in the repository package, logic classes can be found in the services package and API mappings can be found in the controller package. 

This pattern was chosen over the Spring advised 'per entity' pattern, where each entity (e.g. user, document, directory) gets its own package. The reason for this is due to the small size of the API, it will only contain one entity but maybe two or three services. Splitting the packages by entity works great but breaks down quickly once you have a config class or middleware class that doesn´t fall within a specific entity. Where do you put it then? You´d end up with a weird mix of both patterns if you create a middleware or config package. Both techniques are fine, this one just seems more fitting.  

## Installation
> [!IMPORTANT] 
> These steps require you to already have your database installed, if you haven´t done this yet, go do that first.

Since the API is a Java project, you'll first want to make sure you have Java installed, more specifically, Java 21. You can check which version you have installed with the ``java -version`` command. 

[Clone the repo](https://github.com/ikno-the-box-guy/fontys-docs/wiki/The-Repository#cloning-the-repository) if you haven´t already and navigate over to the UserAPI directory. From here you should be able to navigate to ``src > main > resources`` where you should see a ``application.properties.example``. Create a file called ``application.properties``, copy over the data from the example file and then fill in all the fields with your information.

Now that you have all the files setup you should be able to build and run the project. Navigate back to the UserAPI directory and run the command ``mvn install``. After this is done you should be able to start it up using the ``mvn spring-boot:run`` command.

## Security
As said before, the user API is mainly responsible authentication and authorization. This is done using the power of JWT Tokens. These tokens allow for the API to authenticate a user without needing to store anything itself, all the information is carried within the token itself. This is useful because the end user should be authorized on both the user API and the document API without needing to log in twice. Additionally, the document API doesn't have to communicate with the user API to get data like their root directory id, it is already stored in the token itself.   

> Side note: Why call them JWT Tokens if the 'T' already stands for token? Same case for ATM Machine or Chai Tea.

When a user makes a request to the ``/auth/login`` endpoint with the correct credentials, they receive a unique token in response. The token itself gets put it into a secure http-only cookie to prevent xss attacks. The basic user information such as the username and email are sent as the json response body. 

![Token Generation](https://github.com/ikno-the-box-guy/fontys-docs/wiki/img/JWT-Generation.png)

# Database
The backend uses a MySQL (8.0.x) database to keep track of user data. It only stores essential data needed for the user like their log information and username. 

After installing the MySQL server you can use the [setup script](https://github.com/ikno-the-box-guy/fontys-docs/blob/main/UserAPI/db-setup.sql) in the repository to set up the needed tables. This scripts installs the green part of the database diagram.

![DB Diagram](https://github.com/ikno-the-box-guy/fontys-docs/wiki/img/DB-Diagram.png)