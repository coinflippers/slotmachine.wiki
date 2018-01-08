## Environment variables:

The following environment variables need to be entered in CircleCI, in Environment Variables under the project settings. If the column "Required value" is not empty, the variable **must** be set to this value

| Name                                | Required value | Description                                                                           |
|-------------------------------------|----------------|---------------------------------------------------------------------------------------|
| ANSIBLE_HOSTNAME                    |                | the name of the machine where the API lives in Ansible                                |
| ANSIBLE_HOST_KEY_CHECKING           | False          | to make sure Ansible does not fail because of host key checking                       |
| DOCKER_HUB_CONTAINER_NAME           |                | the name of the container to upload to Docker Hub                                     |
| DOCKER_USER                         |                | Docker Hub username                                                                   |
| DOCKER_PASSWORD                     |                | Docker Hub password                                                                   |
| GITHUB_TOKEN                        |                | GitHub webhook token for organization                                                 |
| GITHUB_WEBHOOK_RES_URL              |                | GitHub webhook response URL                                                           |
| JENKINS_USERNAME                    |                | Jenkins username                                                                      |
| JENKINS_PASSWORD                    |                | Jenkins password                                                                      |
| JENKINS_URL                         |                | Jenkins URL                                                                           |
| SLACK_API_TOKEN_STAGING             |                | Slack API token used in staging environment. Starts with xoxp-                        |
| SLACK_API_TOKEN_PRODUCTION          |                | See above, but for production                                                         |
| SLACK_VERIFICATION_TOKEN_STAGING    |                | Slack verification token used in staging environment. Found under "basic information" |
| SLACK_VERIFICATION_TOKEN_PRODUCTION |                | See above, but for production                                                         |

