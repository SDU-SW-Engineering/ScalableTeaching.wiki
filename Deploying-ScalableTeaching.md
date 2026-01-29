This page contains information on how to deploy ScalableTeaching in a production enviornment. If you just want to run ScalableTeaching locally please reffere to the README.md file in the project root

# Requirements
Since ScalableTeaching is a Laravel project and uses Vue 2 for some forntend components it just has the usual requirments

- PHP 8.1
- Comoposer installed
- A MySQL instance
- A Redis instance
- Node ~18
- Yarn (install with Node)

# Installation 

## 1. Installing dependencies
Run `composer install` to install Laravel and the project's dependencies (**Note:** If you are on windows you will need to add `--ignore-platform-req=ext-pcntl --ignore-platform-req=ext-posix` since these packages are not supported on windows and `laravel/horizon` will run without them)

Run `yarn` to install the node dependencies for the frontend.

## 2. Configure environment variables

Copy the `.env.example` to a new `.env` file, and edit the following variables:

1. Setup the authentication. The authentication service uses GitLab's OAuth - configure the values below. If you are uncertain, these can be retrieved by inquirying the IT department.
   (**Note:** if you are running Scalable teaching locally, only `GITLAB_URL` (e.g. `https://gitlab.sdu.dk`), `GITLAB_GROUP` (e.g. the ID of the group Scalable should put repo's in) and `GITLAB_ACCESS_TOKEN` are needed.)
    1. `GITLAB_CLIENT_ID`
    2. `GITLAB_CLIENT_SECRET`
    3. `GITLAB_REDIRECT_URL` should be set to the host and port of your application and append `/login/callback` to it.
    4. `GITLAB_GROUP` Should be set to the id of the group id that all repositories and tasks should be created within.
    5. `GITLAB_URL` should refer to the url of the gitlab instance.
    6. `GITLAB_ACCESS_TOKEN` of the user ScalableTeaching should act as within GitLab.
    7. `GITLAB_WEBHOOK_URL` the link to the WebHook for the GitLab projects (Typically: `https://<YOUR GITLAB URL>/api/reporter`)
2. Configure the database such that the application can establish a connection to your database
    1. `DB_HOST`
    2. `DB_USERNAME`
    3. `DB_PASSWORD`
2. Configure the redis variables 
    1. `REDIS_HOST`
    2. `REDIS_PASSWORD`
    3. `REDIS_PORT`
3. Configure the `SCALABLE_SECRET`. This secret is used to ensure that student's don't tamper with the runner settings within their repo.
4. Configure the `QUEUE_CONNECTION`. If in doubt, use `redis`
5. Configure the `SENTRY_LARAVEL_DSN`. ScalableTeaching has Sentry integration which allows for better logging and tracking of problems