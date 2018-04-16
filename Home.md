# Country Population Slack Chatbot using Python - Windows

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
4. After half minute wait, the virtual environment should be activated.  Now you can use pip3 install on the command prompt to install the “slackclient” library for your Python via the following command: *`pip3 install slackclient`*






