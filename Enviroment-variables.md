![Enviroment variable file content Preview](https://raw.githubusercontent.com/nicokempe/docker-deploy-agent/main/.github/dda-env-preview.png)

| **Variable**      | **Description**                                                                                               | **Default value**                 |
|-------------------|---------------------------------------------------------------------------------------------------------------|-----------------------------------|
| GITHUB_TOKEN      | Your GitHub Personal Access Token, which is required to access the GitHub API. → [Here is a guide](https://github.com/nicokempe/docker-deploy-agent/wiki/Prerequisites#creating-a-github-personal-access-token)             | your_github_personal_access_token |
| GITHUB_REPO_OWNER | The username or organization under which the repository containing the Docker container is hosted.            | repository_owner                  |
| GITHUB_REPO_NAME  | The name of the repository that contains the Docker container.                                                | repository_name                   |
| PACKAGE_NAME      | GitHub Package name                                                                                           | your_package_name                 |
| CHECK_INTERVAL    | The interval at which the agent should check for updates, in milliseconds. 900000 milliseconds → 15 minutes. | 900000                            |