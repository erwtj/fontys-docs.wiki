The document backend is split into two major parts. The API and the database.

# API
The document backend contains a RESTful API that the frontend can interface with. The main responsibility for this API is retrieving/creating documents and directories. 
## Structure
The document API is a Java Spring Boot application that can be built with Maven. Maven is being used as a build tool due to its simplicity, all the dependencies are tracked in the ``pom.xml`` file and can be installed by running ``mvn install``.

> Java 21 is used as SDK since it is a LTS release 

The API follows a controller - service - repository pattern to keep the code clean and organized. Database queries / methods can be found in the repository package, logic classes can be found in the services package and API mappings can be found in the controller package. 

This pattern was chosen over the Spring advised 'per entity' pattern, where each entity (e.g. user, document, directory) gets its own package. This pattern was chosen due to personal preference and parity with the user API. You can read more about it [here](https://github.com/ikno-the-box-guy/fontys-docs/wiki/User-Backend#structure).   

## Installation
> [!IMPORTANT] 
> These steps require you to already have your database installed, if you haven´t done this yet, go do that first.

Since the API is a Java project, you'll first want to make sure you have Java installed, more specifically, Java 21. You can check which version you have installed with the ``java -version`` command. 

[Clone the repo](https://github.com/ikno-the-box-guy/fontys-docs/wiki/The-Repository#cloning-the-repository) if you haven´t already and navigate over to the DocumentAPI directory. From here you should be able to navigate to ``src > main > resources`` where you should see a ``application.properties.example``. Create a file called ``application.properties``, copy over the data from the example file and then fill in all the fields with your information.

Now that you have all the files setup you should be able to build and run the project. Navigate back to the DocumentAPI directory and run the command ``mvn install``. After this is done you should be able to start it up using the ``mvn spring-boot:run`` command.

## Security
The document API uses the tokens handed out by the user API, it never issues them. This does require the secret key to be the same in the two API configs. 

Whenever a request to a protected endpoint gets made, the JWT filter will try and validate the token and read the information from it.   

![Token Filter](https://github.com/ikno-the-box-guy/fontys-docs/wiki/img/JWT-Filter.png)

# Database
The backend uses a MySQL (8.0.x) database to keep track of user data. It stores the user files and directories. 

After installing the MySQL server you can use the [setup script](https://github.com/ikno-the-box-guy/fontys-docs/blob/main/DocumentAPI/db-setup.sql) in the repository to set up the needed tables. This scripts installs the blue part of the database diagram.

![DB Diagram](https://github.com/ikno-the-box-guy/fontys-docs/wiki/img/DB-Diagram.png)

## Separation?
You might be wondering why the document database is separated from the user database. This is due to two reasons:

1. Storage

    The document database uses way more storage than the user database, this is because it needs to keep track of every file ever made. You can assign more resources to the document database as it grows without affecting the storage of the user database. 
    > Hard drives have slower writing times when filled with a lot of data
2. Security

    If there ever is a data leak, the damage would be lessened when the data is split over two databases. If the user database gets leaked you wont have access to the files of the user. And if the document database gets leaked you wont know who is the owner of which file. Of course you wouldn´t even want a leak in the first place.