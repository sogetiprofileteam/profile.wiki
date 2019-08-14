# NO LONGER UP TO DATE - SEE WIKI PAGE ON AZURE DEV OPS

# Front End Information

~~Here you will find the architecture, libraries, methodologies, and best practices the front end will be using. We will be using the [Angular](https://angular.io/) framework. We are currently using version 8.~~

## Get Started
~~1. After installing all the tools, open a PowerShell or Command Line window in your desired source code location and run `git clone https://github.com/sogetiprofileteam/profile.git`
2. In the same window run the command `cd .\profile`
3. In the same window run the command `code .`
4. If you do not have NPM/Node JS installed, go to the Front-End Reference page to see how to install it (you can check by opening command prompt and running `npm version`)
5. Once VSCode opens, run the command `npm i` in the terminal window in VSCode
6. Run the command `ng serve` and navigate to `http://localhost:4200/`
7. Follow the directions for the back end and run it at the same time you run the front end for them to communicate with each other~~

## Tools to Install
* [VSCode](https://code.visualstudio.com/) or preferred IDE
* [Node](https://nodejs.org/en/)
* [Angular CLI](https://cli.angular.io/)
* [Git](https://git-scm.com/)
* [TSLint](https://marketplace.visualstudio.com/items?itemName=ms-vscode.vscode-typescript-tslint-plugin)

## Dependencies
* [Bootstrap](https://getbootstrap.com/) (Grid and misc mixins/functions only)
* [Angular Material](https://material.angular.io/)
* [Normalize.css](https://necolas.github.io/normalize.css/)
* [Lodash](https://lodash.com/)
* [ngx-image-cropper](https://github.com/Mawi137/ngx-image-cropper)
* [file-saver](https://github.com/eligrey/FileSaver.js)
* [docx](https://github.com/dolanmiu/docx)

## Methodologies
* [Git Flow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)
* [State Management](https://dev.to/avatsaev/simple-state-management-in-angular-with-only-services-and-rxjs-41p8)
* [Lazy Loading](https://angular.io/guide/lazy-loading-ngmodules)



# Back End Information

Here you will find the architecture, libraries, methodologies, and best practices the back end will be using. 

## Get Started
~~1. After installing all the tools (VS Code, .NET Core 2.2, Git), open a PowerShell or Command Line window in your desired source code location and run `git clone https://github.com/sogetiprofileteam/profile-api.git`
2. In the same window run the command `cd .\profile-api`
3. Then type `cd sogeti-profile-app`
4. In the same window run the command `code .`
5. If you do not have NPM/Node JS installed, go to the Front-End Reference page to see how to install it (you can check by opening command prompt and running `npm version`)
6. Once VSCode opens, run the command `dotnet restore` in the terminal window in VSCode
7. Run the command `dotnet build`
8. Finally, run the command 'dotnet watch run'and navigate to `http://localhost:5000/swagger/index.html`
9. Swagger UI should display with all the functions of the API~~

## Tools to Install
* [Visual Studio Code](https://code.visualstudio.com/)
* [.NET Core 2.2](https://dotnet.microsoft.com/download) - The framework we are using.
* [Docker](https://www.docker.com/get-started) - Not used currently
* [Postman](https://www.getpostman.com/) - Can use Swagger UI instead
* [Git](https://git-scm.com/downloads)

# Database
* [Elasticsearch](https://www.elastic.co/) - Currently hosted on AWS

## CI/CD
* Azure Pipelines
* Docker with Kubernetes

## Cloud Platform
* AWS

## Other Tools
* Docker - [Editing Docker Approach for Elasticsearch](https://github.com/sogetiprofileteam/profile-api/wiki/Docker-Approach-for-Elasticsearch)

## Testing Framework
* [Here](https://docs.microsoft.com/en-us/dotnet/core/testing/) you can find an introductory to unit testing .NET Applications.

## Architecture
* Dockerized .NET API's using [Microservices ](https://docs.microsoft.com/en-us/dotnet/standard/microservices-architecture/)based on entities? One BIG API?

## Reference Articles
* [.NET CLI](https://docs.microsoft.com/en-us/dotnet/core/tools/?tabs=netcore2x)
* [Git](https://git-scm.com/docs)
* [Docker](https://docs.docker.com/)

## How To Articles
* How to [Dockerize .NET Core Application](https://docs.docker.com/engine/examples/dotnetcore/)
* How to [Deploy Web App Container to Azure with CI Pipelines](https://docs.microsoft.com/en-us/azure/devops/pipelines/apps/cd/deploy-docker-webapp?view=azure-devops)
* How to [Create a .NET API with RESTful Web Services](https://docs.microsoft.com/en-us/aspnet/core/tutorials/first-web-api?view=aspnetcore-2.2&tabs=visual-studio-code)
* How to [Enable Cross-Origin Requests(CORS) for .NET Core](https://docs.microsoft.com/en-us/aspnet/core/security/cors?view=aspnetcore-2.2)