# Tools
* Heroku - Cloud platform for hosting applications
* MongoDB Atlas - Cloud database
* Github Actions - Run tasks automatically


# Continuous Integration
## Workflow
Pull request created -> Run build -> Run unit tests -> Only allow merge to master if tests pass


# Continuous Deployment
Continuous deployment allows new features to be automatically deployed to a production environment once a pull request is merged.

## Workflow
Pull request merged -> Deploy build

## Documentation
### Heroku
[Link to application](https://se701group6-assignment1.herokuapp.com/)

### MongoDB Atlas
Free tier in region `ap-southeast-2`. The DB is currently configured to accept connections from all IP addresses.

### GitHub Actions
An Action is triggered on push to master, which then deploys to Heroku. This requires an `API_KEY` which is located under Secrets under the repo settings.