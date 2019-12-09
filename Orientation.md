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


## Database Setup
This section assumes that you have your own server. If you are attempting a coding challenge, please ignore items 1, 2, 3 below. 

1. Run Steps 1-6 from the [Setup Guide](https://github.com/MarkdaleMGMT/FullDeployment/wiki) to the FullDeployment repo

2. Navigate to transaction methods server and in **ecosystem.config.js** file, replace value for **INVESTMENT_ACNT** with _**investment_user**_ and value for **RAKE_ACNT** with _**rake_user**_. Save and close the file

3. Restart the transaction methods server by typing 
```
pm2 start ecosystem.config.js
```

4. Sign Up new users using admin's referral code : 21232

5. Call Create Investment API to create new investments: [Create Investment API](https://documenter.getpostman.com/view/1176933/S17qR95n?version=latest#0c8fcd1b-a4a5-49e5-bf9c-088053669d3e)

6. Call Deposit, Withdrawal and Global Update APIs for each investment 

###Dev environment setup

To setup your local development follow this [link](https://github.com/MarkdaleMGMT/frontend-app/wiki/Frontend-Setup)