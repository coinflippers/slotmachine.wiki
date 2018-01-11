# Introduction

**This guide is in BETA**

This pipeline is meant for building Slack app APIs in Node. This guide will help you set up the pipeline for your own projects! It should work just fine for any Node API you wish to build, however.

# Prerequisites
The pipeline is meant for an API built in Node/Express/Mongoose and uses Docker heavily. Your project must therefore be written using these frameworks and you must have a Dockerfile that builds your application. We recommend using Jest for testing but another testing framework should work fine.

Please see environment variables at the bottom of the guide to know what you need to start building!

# Project Structure
The files that CircleCI cares about are the following:

```
.
├── __tests__
│   ├── integration
│   │   └── foo.test.js
│   └── unit
│       └── bar.test.js
├── .circleci
│   └── config.yml
├── devops
│   ├── environments
│   │   ├── production
│   │   │   ├── host_vars
│   │   │   │   └── foo
│   │   │   └── inventory.yml
│   │   └── staging
│   │       ├── host_vars
│   │       │   └── foo
│   │       └── inventory.yml
│   ├── roles
│   │   └── foo
│   │       └── tasks
│   │           └── main.yml
│   └── site.yml
├── docker-compose-test.yml
├── Dockerfile
└── package.json
```

# Setup
To set up the CircleCI continuous integration pipeline, follow these steps.

* First, connect your GitHub account to CircleCI.
* Then, in the "Add Project" section of the CircleCI dashboard, click on the repo you wish to add to CircleCI.
* Since you already have a config.yml file, all you need to do is click on "Start Building."
* Immediately cancel it because it will fail without the appropriate environment variables!
* Add the environment variables in the project settings.
* Success! The repo will start building.
* Check the workflows page to see the pipeline in action.


# Environment variables:
The following environment variables need to be entered into CircleCI, in Environment Variables under the project settings (Projects -> click the gear to the right of the project name). If the column "Required value" is not empty, the variable **must** be set to this value. It's probably faster to use [the API](https://circleci.com/docs/api/v1-reference/#add-environment-variable). See below the table for a JSON document you can edit and send into the API.

You can skip any variables with PRODUCTION in the name if you are not planning on setting up a production machine yet. Just don't click on the "release" step in the CircleCI dashboard because it **will** fail!

| Name                                | Required value | Description                                                                           |
|-------------------------------------|----------------|---------------------------------------------------------------------------------------|
| ANSIBLE_HOSTNAME                    |    | the name of the host machine in Ansible                              |
| ANSIBLE_HOST_KEY_CHECKING           | False          | to make sure Ansible does not fail because of host key checking                       |
| DOCKER_HUB_CONTAINER_NAME           |                | the name of the container to upload to Docker Hub.                                    |
| DOCKER_USER                         |                | Your Docker Hub username                                                                   |
| DOCKER_PASSWORD                     |                | Your Docker Hub password                                                                   |
| STAGING_URL | | The domain name/IP of the API in staging. |
| PRODUCTION_URL | | See above, but for production |
| WORKING_DIRECTORY | | Working directory of the API Docker container |

```JSON
{
  "ANSIBLE_HOSTNAME":"",
  "ANSIBLE_HOST_KEY_CHECKING":"False",
  "DOCKER_HUB_CONTAINER_NAME":"",
  "DOCKER_USER":"",
  "DOCKER_PASSWORD":"",
  "PRODUCTION_URL":"",
  "STAGING_URL":"",
  "WORKING_DIRECTORY":""
}
```