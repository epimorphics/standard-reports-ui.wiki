# Price Paid Standard Reports UI

This project provides a straighforward user experience for users who want to
define and download a Price Paid Standard Report. Standard Reports aggregate
various slices of Price Paid (PPD) data, according to property type, region and
date. The basic workflow is fairly simple: users step through a wizard interface
making selections for the various report criteria, then at the end they click to
download the selected report which will kick off a background batch job, using
our report generator API. This batch job will either return with the report
download link, if a report with those options has already been generated and
cached, or a queue position as the job moves up the batch queue.

Please see the other repositories in the [HM Land Registry Open
Data](https://github.com/epimorphics/hmlr-linked-data/) project for more
details.

## Operator Notes
### Runtime Configuration environment variables

We use a number of environment variables to determine the runtime behaviour of
the application:

| name                       | description                                                             | default value              |
| -------------------------- | ----------------------------------------------------------------------- | -------------------------- |
| `API_SERVICE_URL`          | The base URL from which data is accessed, including the HTTP scheme eg. | None                       |
|                            | <http://localhost:8081> if running a `standard-reports-manager service` locally         |                            |
|                            | <http://standard-reports-manager:8080>  if running a `standard-reports-manager docker` image locally    |                            |
| `SECRET_KEY_BASE`          | See [description](https://api.rubyonrails.org/classes/Rails/Application.html#method-i-secret_key_base). | |
|                            | For `development` mode a acceptable value is already configured, in production mode this should be set to the output of `rails secret`. | |
|                            | This is handled automatically when starting a docker container, or the `server` `make` target | |
| `SENTRY_API_KEY`           | The DSN for sending reports to the PPD Sentry account                   | None                       |

## Developer Notes
- [Additional Information](https://github.com/epimorphics/standard-reports-ui/wiki/Additional-Information)
  * [Coding standards](https://github.com/epimorphics/standard-reports-ui/wiki/Additional-Information#coding-standards)
  * [Tests](https://github.com/epimorphics/standard-reports-ui/wiki/Additional-Information#tests)
  * [Issues](https://github.com/epimorphics/standard-reports-ui/wiki/Additional-Information#issues)
  * [Deployment](https://github.com/epimorphics/standard-reports-ui/wiki/Additional-Information#deployment)
    + [entrypoint.sh features](https://github.com/epimorphics/standard-reports-ui/wiki/Additional-Information#entrypointsh-features)
- [Running the app](https://github.com/epimorphics/standard-reports-ui/wiki/Running-the-app)
  * [Locally](https://github.com/epimorphics/standard-reports-ui/wiki/Running-the-app#locally)
    + [Running Rails as a server with a sub-directory via Makefile](https://github.com/epimorphics/standard-reports-ui/wiki/Running-the-app#running-rails-as-a-server-with-a-sub-directory-via-makefile)
  * [As a docker container](https://github.com/epimorphics/standard-reports-ui/wiki/Running-the-app#as-a-docker-container)
  * [Development and Production mode](https://github.com/epimorphics/standard-reports-ui/wiki/Running-the-app#development-and-production-mode)
- [Running the Standard Reports Manager](https://github.com/epimorphics/standard-reports-ui/wiki/Running-the-Standard-Reports-Manager)
  * [Building and running from standard reports manager repository](https://github.com/epimorphics/standard-reports-ui/wiki/Running-the-Standard-Reports-Manager#building-and-running-from-standard-reports-manager-repository)
  * [Running an existing ECR image](https://github.com/epimorphics/standard-reports-ui/wiki/Running-the-Standard-Reports-Manager#running-an-existing-ecr-image)
  * [Running as a docker container](https://github.com/epimorphics/standard-reports-ui/wiki/Running-the-Standard-Reports-Manager#running-as-a-docker-container)