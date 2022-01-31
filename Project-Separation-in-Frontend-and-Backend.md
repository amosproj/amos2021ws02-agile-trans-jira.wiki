# Motivation
Jira Server and datacenter are developed in Java. However, modern web applications nowadays are mostly based on other languages i.e. Javascript. As a result, we develop complicated parts of the frontend separated from the Jira Add On project, package the application and inject it to the main addOn.

# Project Setup
The project is separated in two main folders: Frontend and Backend. The Frontend part contains a react app, which generates the frontend view. We are using webpack to package this code to several javascript files and deploy it in the backend folder, where the backend can deploy this information and fill it with further issues.

## Frontend in Depth
Below you can find a small Infographic of the frontend and explainations how we use these folders:

		Frontend
		  |
		  |-- src/ //Contains the actual react sources
		  |-- package.json //Contains project dependencies in React
		  |-- webpack.config.js // Contains the deployment parameters for webpack
		  |-- pom.xml // Contains the Maven deployment information

### Usage
In order to use the frontend code, it is not required to install further stuff than for the execution of the pom file. The pom file will download node.js, build the project and start the webpack configuration.

In order to start the project type

```atlas-mvn package``` In the frontend folder.

### Add more React sources
In order to add a new react source, create an exportable react component and afterwards add it to the webpack.config.js. Dependencies required by your component have to be saved to the package.json - Either by using npm or by manually choosing a version.

## Backend in Depth

