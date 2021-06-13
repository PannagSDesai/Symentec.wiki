

# **Welcome to the Automated Symantec Site Review Tool wiki!**


This tool can be used to automate the process of checking website category from Symantec's site review website (https://sitereview.bluecoat.com/).

A simple GUI tools has been designed that allows you to add an excel sheet containing the list of websites in the first column. 
The application searches one-by-one with slight delay and when completed , throws a relevant message.

A message could be "Completed" or in case a per-captcha is required, the same would be conveyed through the dialog box. The user in the later case would be required to manually go to the site review website and then crack the captcha.

Also, all the sites which were successfully reviewed will have their categories updated in the second column.

The Repo contains both the python file and an executable which can be run directly on windows without any dependencies having to be installed.


