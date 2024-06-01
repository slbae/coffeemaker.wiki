# Developer's Guide
The developer's guide details how to setup, test, and run CoffeeMaker.

### Import CoffeeMaker into Eclipse Workspace
If you cloned your repository on the command line, you'll need to add a reference to the repository in Eclipse by adding a local repository in the Git Repositories view.

If you cloned your repository using eGit, the repository will be listed in the Git Repositories view.

In the Git Repositories view, select the Refresh button in the top level tool bar. This will update the Eclipse view of the repositories as updated on your file system.

#### YOU MUST DO THE FOLLOWING EXACTLY OR YOUR PROJECT WON'T LAUNCH IN A BROWSER!


To import your project:

* Right click in the **Package Explorer** and select **Import**... > **Maven** > **Existing Maven Projects.**
* Browse to your repository location
* Select /CoffeeMaker/pom.xml
* Click **Finish**

Give your workspace time to build. If you run into issues with your project building, you may want to shut down Eclipse, delete the .m2 directory in your user directory and restart Eclipse with a fresh Maven setup.

### CoffeeMaker Properties
Similar to CoffeeMaker, there's a properties file that need to be set up for CoffeeMaker to talk with your database. Copy CoffeeMaker/src/main/resources/application.yml.template to CoffeeMaker/src/main/resources/application.yml and add in your database credentials. Do not rename the file or it will break the gitignore setup

### Run CoffeeMaker on Eclipse with Spring
To run CoffeeMaker:

1. Right-click on CoffeeMaker in Eclipse
2. Select Run As -> Java Application...
3. Click "OK"

Once the server is running, open your favorite browser and go to http://localhost:8080/CoffeeMaker. You will see the login page.

### Setting up an Additional User 
An additional user can be added by following the steps below. 

1. You will only need to create a model class for the user you want to add. Since the new user will be extending the User.java class no new repository, API, and service class will be necessary. 
2. In order to make the new user the model class needs you need to add the entity tag. They will only require a constructor that requires a username, password, and role field. The constructor will call user with these fields. 
3. Any additional functionality can be added in this class. If new functionality is added here, it may need to be added in a given service and api controller class that applies to the new functionality. For example, when fulfilling an order functionality was added in the Staff.java class, additional implementation of this functionality was needed in the APIOrderController and OrderService classes.

### Setting up Additional Functionality 
Additional functionality can be added by following the steps below. 

1. If additional functionality requires the addition of a new object, you will need to create a new model, repository, service, and API controller class. 
2. If additional functionality does not require a new object then you will only need to make changes pertaining to the object you are adding functionality for. 

### Run Tests
You can run all of the tests at once by right clicking on the src/test/java folder and selecting Run As > JUnit or you can run the tests by type by selecting each package and then selecting Run as > JUnit Test.

If tests seem to fail for no reason, drop your database (through MySQL Workbench or similar) and rerun.

### Run CheckStyle
CoffeeMaker has been set up with the CSC Checkstyle configuration in src/test/resources/reporting/csc_checkstyle.xml. The requirement for the @author tag has been removed, so you can update your local Checkstyle to use the updated configuration file in your CoffeeMaker project.

### Run Maven Build
Maven is set up to run locally so you can start testing what the build will look like on Github Actions. The goals are clean test checkstyle:checkstyle.

If you don't want to use Eclipse, you can also run CoffeeMaker in development mode directly from the command line. To run the main CoffeeMaker server, run mvn spring-boot:run. Note that to run any of these, you'll need to have Maven on your path. If you do not, instructions are available [here](https://maven.apache.org/install.html).

### Push to GitHub
After the initial configuration is complete and your CoffeeMaker is working locally, one team member should push the project to [GitHub](http://github.ncsu.edu/*). Ensure that the project structure is correct.

### Share Project
The other team members should now clone the repository and import CoffeeMaker to their workspace by following the instructions starting with "Import CoffeeMaker into Eclipse Workspace", above. Don't forget to import as a Maven project and set up your database properties!

# CoffeeMaker REST API Information
When developing API endpoints, you can test endpoints to make sure they are working correctly within the system by following the steps below.

1. Make a POST request to /login with a valid username + password by logging into the system when its running.

2. Make any requests to API resources (/api/v1/**). You do not need to supply a username and password for these requests -- Spring will keep track of the session and authenticate automatically as long as you remain in the current session.

### Test Naming Conventions
Unit tests must have Test in their name. *Test or Test* are valid names. This will ensure that unit tests are run via the surefire plugin.
