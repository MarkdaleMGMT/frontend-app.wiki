### Project Architecture
![image](https://user-images.githubusercontent.com/8964380/52172435-f7c64d00-273c-11e9-8337-a92495ad6b07.png)

### Functional Documentation

To gain a little insight over the functionality of multiple investment, multiple currencies, read the following guide:
[Multiple Investments, Multiple Currencies](https://github.com/MarkdaleMGMT/transaction-methods/wiki/Multiple-Investments,-Multiple-Currencies)

### API Documentation 

The following are documentations of all the APIs that have been developed. To use them correctly, you will need to replace the IP with that the provided server instance.

* [Transaction Methods API Documentation](https://documenter.getpostman.com/view/1176933/S17qR95n?version=latest#d6326c1f-f061-4f1f-9930-e48228b26dba)
* [Frontend API Documentation](https://github.com/MarkdaleMGMT/frontend-methods/wiki/API-Documentation)

### Frontend Design 
* [Adobe XD Design](https://xd.adobe.com/spec/ed01eb41-1d41-4fb1-7df9-28244e83c8a4-9b30/)

### Git Repos

The Git Repos that you will be working for front-end development:
* [Frontend Server](https://github.com/MarkdaleMGMT/frontend-server): NodeJS server for Frontend API
* [Frontend App](https://github.com/MarkdaleMGMT/frontend-app): Dashboard React App 
* [Transaction Methods Sever](https://github.com/MarkdaleMGMT/transaction-methods): checkout **feature-multiple-currency** branch and run that

### Git Workflow

Through out project development we will be following the process documented in guide: [Git Workflow](https://github.com/MarkdaleMGMT/transaction-methods/wiki/Project-Development-&-Git-Workflow). The status on the project tab should reflect the development status.

1. A develop branch has been created on the **frontend-server** and **frontend-app** repos. 
2. On the **frontend-app** repo, each page assigned will be a new feature-branch. Once you have developed and tested the feature, it will be pushed to _**develop**_ branch. Once the develop branch has been tested and is stable, it will be pushed to the _**master**_ branch.
3. Similarly on the **frontend-server** repo, each API will be a new feature-branch.


## Connecting to Existing Database
When running locally there is no need to run the back-end but in order to see back-end changes, connect to one of our servers.

Go to the [config file](https://github.com/MarkdaleMGMT/frontend-app/blob/develop/src/config.js) in the frontend-app in your code editor. 

Make sure serverIP is set to whatever server IP we provide to you (we will point you to a server with data if you ask for one). 

## Dev environment setup

To setup your local development follow this [link](https://github.com/MarkdaleMGMT/frontend-app/wiki/Dev-Environment-Setup)