## Introduction

This pipeline is meant for building Slack app APIs in Node. This guide will help you set up the pipeline for your own projects!

## Prerequisites

The pipeline is meant for an API built in Node/Express/Mongoose and uses Docker heavily. Your project must therefore be written using these frameworks and you must have a Dockerfile that builds your application. We recommend using Jest for testing but another testing framework should work fine.

Please see environment variables at the bottom of the guide to know what you need to start building!

## Project Structure

The files that CircleCI cares about are the following:

```
.
├── __tests__
│   ├── integration
│   │   └── foo.test.js
│   └── unit
│       └── bar.test.js
├── .circleci
│   └── config.yml
├── devops
│   ├── environments
│   │   ├── production
│   │   │   ├── host_vars
│   │   │   │   └── foo
│   │   │   └── inventory.yml
│   │   └── staging
│   │       ├── host_vars
│   │       │   └── foo
│   │       └── inventory.yml
│   ├── roles
│   │   └── foo
│   └── site.yml
├── docker-compose-test.yml
├── Dockerfile
└── package.json
```

## Setup

To set up the CircleCI continuous integration pipeline, follow these steps.

* First, connect your GitHub account to [CircleCI](https://www.circleci.com).
* Then, in the "Add Project" section of the CircleCI dashboard, click on the repo you wish to add to CircleCI.
* Since you already have a config.yml file, all you need to do is click on "Start Building."
* Add the environment variables in the project settings.
* Success! The repo will start building.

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
| PRODUCTION_URL | | The domain name/IP of the API in production. Needed for the smoke test to know what server to curl |
