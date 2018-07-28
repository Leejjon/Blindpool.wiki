# Setting up
You need the following stuff available on the command prompt:
- Google Cloud SDK 164.0.0
- Java 8 (for backend only)
- Maven 3.3.9 (for backend only)
- NPM 6.2.0 (for frontend only)

Some extra steps to get the Google Cloud SDK working:
- Have a Google Cloud Account set up using 'gcloud init'. 
- Have the app-engine-java extensions installed using the 'gcloud components install app-engine-java' (as of writing version 1.9.54).

# Frontend
See npm instructions.
- Run `npm run build`

- Run `gcloud app deploy` in the frontend folder.

# Backend
The project is build using maven. 

So... 
- Type `mvn clean install` to build the project.
- Type `mvn appengine:run` to run it locally.
- Type `mvn appengine:deploy` to deploy it to app engine in the cloud.

If there are updates for the gcloud command use 'gcloud components update'.
