# Country Population Slackbot via Python on Windows

### Prerequisite 
Here are a list of things to have before starting this tutorial:
* Have Python 3 installed
* Have pip and virtualenv to address Python application dependencies
* Have a free Slack account and create a workspace


***

### STEP 1 – Create Virtual Environment for Chatbot
1. Create a folder “CountryPopBot” in C drive, open a command prompt and use this command: *`cd C:\CountryPopBot`*

2. After you are at “C:\CountryPopBot”, use the following command to create a virtual environment: *`virtualenv CountryPopBot`*

3. Activate the virtual environment via running “activate.bat” in your Python.  Note the path to “activate.bat” depends on where you installed Python on your Windows machine.  The command below is an example only, but in most cases the path to “activate.bat” on your machine follows similar pattern. *`C:\Users\xxx\AppData\Local\Programs\Python\Python36\Lib\venv\scripts\nt\activate.bat`*

4. After half minute wait, the virtual environment should be activated.  Now use pip3 install on the command prompt to install the “slackclient” library for your Python via the following command: *`pip3 install slackclient`*


***
### STEP 2 – Create Slack App
1. Assume you already signed in to Slack and suppose you have created a workspace called “TestSpace” (see https://get.slack.help/hc/en-us/articles/206845317-Create-a-Slack-workspace on how to create Slack workspace) at https://testspace2.slack.com (example).    

2. Visit https://api.slack.com/apps/new to create a new Slack app for your chatbot.  At the popup window, use “Country Population Bot” as App Name and select “TestSpace” from the drop-down menu, and click “Create App” green button to create app. 
![](https://github.com/dennisypan/CountryPopBot_images2/blob/master/1z.PNG)

3. After the app got created, keep the configuration page open



***
### STEP 3 – Configure Slack APIs and App
1. Click on “Bot Users” tab on left side panel, and click “Add a Bot User” button.

2. At the resulting page, type in “Display name” and “Default username”, and click “Add Bot User” button:
![](https://github.com/dennisypan/CountryPopBot_images2/blob/master/1zz.PNG)

3. After this is done, click “Save Changes”
![](https://github.com/dennisypan/CountryPopBot_images2/blob/master/1zzz.PNG)

4. Click on “Install App” tab on left side, and click “Install App to Workspace” green button:
![](https://github.com/dennisypan/CountryPopBot_images2/blob/master/2q.PNG)
 
5. Click “Authorize” button in the authorization page, and you enter this page with Slack tokens for the app:
![](https://github.com/dennisypan/CountryPopBot_images2/blob/master/3.PNG)

6. Copy “OAuth Access Token” and “Bot User OAuth Access Token” you see to your notepad.