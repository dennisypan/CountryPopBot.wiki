### Starting your Chatbot
If you closed the command prompt, the virtual environment for your chatbot will close too.  To start your chatbot via command prompt again, do the following on the command prompt:

1. Enter the “CountryPopBot” folder on the C drive of your Windows PC via the following command:
**`cd C:\CountryPopBot`**


2. After you are at “C:\CountryPopBot”, use the following command to create a virtual environment: 
**`virtualenv CountryPopBot`**


3. Activate the virtual environment via running “activate.bat” in your Python.  Note the path to “activate.bat” depends on where you installed Python on your Windows machine.  The command below is an example only, but in most cases the path to “activate.bat” on your machine follows similar pattern.
**`C:\Users\xxx\AppData\Local\Programs\Python\Python36\Lib\venv\scripts\nt\activate.bat`**


4. Issue the following command on command prompt to set the SLACK_BOT_TOKEN (just replace the underline area after the = sign with “Bot User OAuth Access Token” you copied to your notepad):
**`set SLACK_BOT_TOKEN=________________________`**

4e. NOTE: For (1), if you use a Mac machine, use "export" instead of "set".  So in this case you use: ***`export SLACK_BOT_TOKEN=________________________`***

5. Issue the follow command to run the chatbot: 
**`python CountryPopBot.py`**


6. On your browser, go to your “TestSpace” workspace on Slack at https://testspace2.slack.com (example), and play with your **@Country Population** chatbot!  Always use "help" to see which commands you can use on this chatbot.  

7. To terminate the chatbot you created, do “Ctrl - c” on command prompt. 

8. If you did not close the command prompt and want to restart the chatbot immediately, issue the command **`python CountryPopBot.py`**  
