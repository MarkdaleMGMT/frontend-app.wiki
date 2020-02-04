***
### Basic Setup
#### (skip steps previously installed and continue with forking below):
#### Download code editor of choice: 

[Visual studio](https://code.visualstudio.com/download), [sublime](https://www.sublimetext.com/3), [ATOM](https://flight-manual.atom.io/getting-started/sections/installing-atom/)

#### Setup git:

Through the [site](https://git-scm.com/downloads) or terminal:

Linux:
```
sudo apt-get install git
```
Mac:
```
brew install git
```
Windows:

Install through the site: https://gitforwindows.org/

#### Setup github account:
[GitHub](https://github.com/)

#### Configure GitHub with code editor:
```
git config --global user.name "your github username"
git config --global user.email "your email registered on github"
```
#### Add SSH key:

Add SSH key to your github account to save time with cloning later.

#### Generate new SSH key:
```
ssh-keygen -t rsa -b 4096 -C "your email registered on github"
```
You will be prompted to enter a a file to save the key. You can hit Enter to default.

Then add a secure paraphrase of your choice.

#### Next:
```
eval $(ssh agent -s)
```
#### Then:
```
ssh-add ~/.ssh/id_rsa
```
#### Followed by:
```
clip < ~/.ssh/id_rsa.pub
```
This will copy the SSH key to your clipboard

#### Lastly:

Go to this [GitHub link](https://github.com/settings/keys), click on New SSH key and hit paste in the Key section.

#### Download Node.js:
[Node](https://nodejs.org/en/download/) which will also include npm.

Check if Node and npm have successfully installed by running in your terminal:

```
node -v
```
```
npm -v
```
Both should show version number if successful.
***
### Fork repo frontend-app:

From MarkdaleManagement github, fork the [frontend-app](https://github.com/MarkdaleMGMT/frontend-app)

![](https://github.com/MarkdaleMGMT/frontend-app/blob/37e5329a8d2f8318b6591f6814f9cbf004f89505/20191212_145957.png)

Alternatively, you can fork a repo from the terminal by running:
First you will need to install [hub](https://hub.github.com/)

Run (if you have homebrew, otherwise check the hub link above for alternative installation):
```
brew install hub
git config --global hub.protocol https
```
then to fork:
```
git clone <name of github repo>
cd <name of github repo>
git fork
```

### Create folder:
Create a folder on your computer to hold the project

Can do it via the terminal by running:
```
mkdir "new folder name"
```
then go into the folder:
```
cd "new folder name"
```

### Clone frontend-app:

```
cd "Your new folder"
```
```
git clone git@github.com:"your github account name"/frontend-app.git
```


### Run app locally on your computer:
```
cd frontend-app/
```
```
npm install
```
```
npm start
```
To connect to local host, use http://localhost:3000 in the browser.

### Setup for remote instance

To be able to connect to a remote instance, you will need to install an SSH Client.

#### For Linux:

Run in terminal:
```
sudo apt-get update
```
then:
```
sudo apt-get install -y putty
```

#### For Mac:
Go to command line and type:
```
ssh username@ip address
```

#### For Windows:
Download from [site](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)

#### For Connecting to a remote instance go to [docs](https://github.com/MarkdaleMGMT/transaction-methods/wiki/Connecting-to-a-remote-instance)

### Making changes to your work

In order to make changes and update the server:

1. Edit on your local machine
2. Push to GitHub (see Next Step docs below for how to push to GitHub)
3. Pull changes to the server by running the following lines in your SSH client:
```
cd FullDeployment
cd frontend-app
git pull
cd ..
sh setupFrontendApp.sh frontend-app
```

### Viewing changes in the browser

To view changes you will need a server IP address and a user to login, please ask us for those details.


#### [Next Step: Using Git and GitHub](https://github.com/MarkdaleMGMT/frontend-app/wiki/Using-Git-and-Github)

#### For server setup and update refer to the [docs](https://github.com/MarkdaleMGMT/transaction-methods/wiki)


