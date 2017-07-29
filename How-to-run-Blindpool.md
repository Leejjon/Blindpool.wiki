You need the following stuff available on the command prompt:
- Java 8
- Maven 3.3.9
- Google Cloud SDK 135.0.0

Some extra steps to get the Google Cloud SDK working:
- Have a Google Cloud Account set up using 'gcloud init'. 
- Have the app-engine-java extensions installed using the 'gcloud components install app-engine-java'.

The project is build using maven. 

So... 
- Type `mvn clean install` to build the project.
- Type `mvn appengine-maven-plugin:run` to run it locally.
- Type `mvn appengine-maven-plugin:deploy` to deploy it to app engine in the cloud.
