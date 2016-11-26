You need the following stuff available on the command prompt:
- Java 7 (current version of App Engine doesn't support Java 8 yet)
- Maven 3.3.9
- Google Cloud SDK 135.0.0

Some extra steps to get the Google Cloud SDK working:
- Have a Google Cloud Account set up using 'gcloud init'. 
- Have the app-engine-java extensions installed using the 'gcloud components install app-engine-java'.


The project is build using maven. 

So... 
- Type 'mvn clean install' to build the project.
- Type 'mvn jetty:run-exploded' to run the project locally at http://localhost:8080
 (or just open it in Netbeans and run it on tomcat using the gui)
- Type 'mvn appengine:devserver' to run the project locally using the app engine maven plugin.
- Type 'mvn appengine:update' to update it on the server.
