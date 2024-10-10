The user backend is split into two major parts. The API and the database.

# API
The backend has a RESTful API that the frontend can interface with. The main responsibility for this API is authentication and authorization. 
## Structure
The API is a Java Spring Boot application. Maven is being used as a build tool due to its simplicity, all the dependencies are tracked in the ``pom.xml`` file and can be installed by running ``mvn install``.

> Java 21 is used since it is a LTS release 
## Installation
Since the API is a Java project, you'll first want to make sure you have Java installed, more specifically, Java 21. You can check which version you have with the ``java -version`` command. 

## Security

# Database
The backend uses a MySQL database to keep track of user data. It only stores essential data needed for the user.
## Installation