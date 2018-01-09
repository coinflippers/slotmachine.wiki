A slack application needs to be created for the application:
[Slack API](https://api.slack.com/apps)

### Add the following /-commands to the slack app
**for teachers:**  
/createexam - https://${slackapi}/exams  
**for students:**  
/bookexam - https://${slackapi}/exams/book  


**Temporary /-commands this could be created with a script (the same script the teachers use for generating github repos?)**  
**for teachers:**  
/addusers - https://${slackapi}/users  
/initcourse - https://${slackapi}/courses  
**for students:**  
/addrepo - https://${slackapi}/exams  

### Setting up the API to the point where the imaginary script would finish
from a channel with the 0dv000-test structure as a teacher init the course by  
`/initcourse`  
Add all the students in the course by:  
`addusers ab224cd de224fg`  
the names added should correspond with the user.name in slack which would be the LNU-username (ab224cd) in the coursepress Slack workspace.