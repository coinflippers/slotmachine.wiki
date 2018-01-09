1. Go to settings "Manage Jenkins"
2. then "configure system"
3. Under github server press advanced and choose the dropdown called "Manage additional GitHub actions" and choose convert login and password to token, add credential and press Create token credentials  
4. Choose add Github server (not enterprise) and add the credentials that where created in step 3.
5. Add the URL to the SlackTestAPI in the Ping Url plugin, should end with /repos/hooks

Notes:
install node (should we user docker instead)  
install github authentication plug-in
https://nodejs.org/en/download/package-manager/
Jenkins are currently running at:
http://194.47.174.62:8080/
