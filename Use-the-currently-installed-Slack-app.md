# IMPORTANT!!!

All commands must be preceded with either staging- or production- depending on the environment you wish to test. For example, instead of `/whatsmyname`, run `/staging-whatsmyname` or `/production-whatsmyname`. Slack has auto-completion for slash commands though, so that will help.

### Join the Slack workspace

* [https://coinflippers.slack.com](https://coinflippers.slack.com)
* Run `/whatsmyname` in Slack and create a repository in the `https://github.com/0dv000` organization named `<yourname>-exam-1`.

### Setting up the API to the point where the imaginary script would finish

From the channel called 0dv000, as a teacher init the course by issuing:

* `/initcourse`

Add all the students in the course by:

* `/addusers ab224cd de224fg`

The names added should correspond with the user.name in slack which would be the LNU-username (ab224cd) in the coursepress Slack workspace. Your workspace username can be found by using `/whatsmyname`.

Then add the repos that needs a webhook for the release event:

* `/addrepo https://github.com/0dv000/xx000xx-exam-1`

Again, these slash commands are for testing purposes and shouldn't be a part of the application once it's deployed on coursepress.

### How to use the API once a course started

When the teachers thinks it's time to schedule an exam run:

* `/createexam` and follow the instructions in the dialog. Important: the exam name has to correspond to the repo name, i.e. `exam-1`.

* Use `/listexams` to list the newly created exam. By clicking on the Book button, the available exam meeting times are shown.

On each release a student does the tests will be run on the CI server and depending on the results a message will be sent to the student either with which tests failed or with the good news that they now can book an examtime.

The student then books an exam by:

* `/bookexam` and chooses a time from the list.

The teachers can use `/listexams` to show all the booked exam times  
The student can see their booked exam time by `/whatsmyname`  

### Structures to follow
The name of the github organization and the Slack channel name need to match up to the "-" e.g:  

* GitHub org name: `0dv000`  
* Slack channel name: `0dv000-test`  

The repo name needs to have the following naming convention:
`ab000cd-exam-1` (exam could be any word and the number could be any number)

### Slack commands

**IMPORTANT!!** Add `production-` or `staging-` before each command with a hyphen to access the staging or production machine respectively. For example: `/staging-createexam` to create an exam.

**For teachers:**

* `/createexam`  
* `/listexams`  

**For students:**

* `/bookexam`  
* `/myexamtime`  

**Temporary /-commands that could be created with a script (the same script the teachers use for generating github repos?)
for teachers:**  
* `/addusers`  
* `/initcourse`  

**For students:**

* `/addrepo`  
* `/whatsmyname`  