---
sidebar_position: 2
---

# WordPress - Checklist

Please work through every item before you submit this project.
If you added anything beyond these requirements, mention it briefly so your mentor can review it when needed.

## 1. Repository

### Existing files

- [X] A `.gitignore` file exists and excludes all irrelevant content from the Git repository.
- [X] A `docker-compose.yaml` exists and meets the requirements below.
- [X] A `README.md` file exists and is written according to the criteria below.
- [X] The repository contains no further files unless they are explicitly named and described in the `README.md`.

### docker-compose.yaml

- [X] Two services are defined: `wordpress` and `db`.
- [X] An env configuration for the `wordpress` service configures all non-critical variables (no auth!).
- [X] Volumes are configured for the database, so that the content is persisted on a file system.
- [X] Both services run in the same network.

### README.md

- [X] The README contains a table of contents (ToC).
- [X] A section with a description of the repository exists. It names the main contents and the purpose of the repository.
- [X] A "Quickstart" section is part of the README. It briefly lists the prerequisites and describes how to get started quickly.
- [X] A detailed version of the quickstart exists as a "Usage" section. It explains the configuration in more detail, including how to modify relevant parts to get different results.

## 2. Documentation

Document your code and your project in the repository in the form of a README file.
The documentation language for all projects (and related materials) is English.

## 3. Hints

### Security hints

- [X] Do not store SSH keys in the workspace of your Git repository.
- [X] Do not store passwords, tokens, or user names in your code. Use environment variables instead.
- [X] Do not store IP addresses or other sensitive information in a Git repository.

### Code conventions

- [X] Build args, environment variables, and shell variables follow the naming convention `UPPER_CASE_WITH_UNDERSCORE`.
- [X] Always use the `{}` notation when you reference a variable to avoid interpretation errors: `${SOME_VAR_VALUE}` instead of `$SOME_VAR_VALUE`.
- [X] Configure default values for build args or environment variables, but only where it makes sense.
- [X] Critical configuration such as tokens or passwords is not stored in the code repository. Pass it into a container instead, for example via an `.env` file.

## 4. Testing

Before you submit the project, make sure that you have tested the following:

- [X] WordPress is reachable at the IP address of your cloud VM on port `8080`.
- [X] You can log in with the admin user credentials you configured and navigate WordPress.
- [X] After a restart of the setup, the configured data is still available and is not deleted or overwritten.
- [X] The service containers restart as soon as an error terminates the container.
