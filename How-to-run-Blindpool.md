# Setting up
You need the following stuff available on the command prompt:
- Google Cloud SDK 164.0.0
- NPM 6.2.0 (for frontend only)
- Java 8 (for backend only)
- Maven 3.3.9 (for backend only)

Some extra steps to get the Google Cloud SDK working:
- Have a Google Cloud Account set up using 'gcloud init'. 
- Have the app-engine-java extensions installed using the 'gcloud components install app-engine-java' (as of writing version 1.9.54).

If there are updates for the gcloud command use 'gcloud components update'.

# dispatch.yaml routing file
In the root folder of the project, you will find the dispatch.yaml file where is defined which url goes where. The main url is blindepoule.appspot.com, and different paths can be routed to different services.

We have two services:
- default - The react frontend hosted by appengine nodejs standard. I wanted to call this "frontend", but app engine requires you to have one called default.
- backend - The backend hosted by appengine java standard. 

When you want to update the dispatch.yaml file:
- Modify the file, save and run `gcloud app deploy dispatch.yaml`

# Frontend
## Updating npm on Windows 10
- Run PowerShell as Administrator
- Run `Set-ExecutionPolicy Unrestricted -Scope CurrentUser -Force`
- Run `npm install -g npm-windows-upgrade`
- Run `npm-windows-upgrade`

## Commands (executed in frontend folder)
- Run `npm start` to start a local dev server.
- Run `npm run build` to create a build of only static files that can be uploaded.
- Run `gcloud app deploy --version=5` to deploy to Google App engine. If you don't want to override the production environment, use the --no-promote flag.

# Backend
The project is build using maven. 

So... 
- Type `mvn clean install` to build the project.
- Type `mvn appengine:run` to run it locally.
- Type `mvn appengine:deploy` to deploy it to app engine in the cloud.
