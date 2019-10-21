# AWS Architecture and Deployment

## Architecture

The API and web server are each separate Elastic Beanstalk (EB) applications using Docker images stored in Amazon's Elastic Container Repository (ECR).

The database is hosted in Amazon's Relational Database Service (RDS). The database Docker image is only used for local development.

## Deployment

### Update API or web images

If there is any code change to the API or web client, or a new resource for the web server, a new image for that service is required.

- Create images
  - Navigate to root of repository.
  - `docker build -t djambi-api -f api/api.host/Dockerfile .`
  - `docker build -t djambi-web-aws-dev -f web/aws.dev.dockerfile .`

- Authenticate Docker CLI with AWS
  - `Invoke-Expression -Command (aws ecr get-login --no-include-email --profile <local profile name>)`
  - This will authenticate Docker CLI for 12 hours.
  - (`aws ecr get-login --no-include-email` will get a Docker CLI command to authenticate. The outer Powershell command will invoke the result of its argument.)
  - (Make sure you have a local profile setup for AWS authentication.)

- Tag images with ECR repository name.
  - `docker tag djambi-api:latest <amazon-account-id>.dkr.ecr.<region>.amazonaws.com/djambi-api`
  - `docker tag djambi-web-aws-dev:latest <amazon-account-id>.dkr.ecr.<region>.amazonaws.com/djambi-web`

- Push images to ECR
  - `docker push <amazon-account-id>.dkr.ecr.<region>.amazonaws.com/djambi-api`
  - `docker push <amazon-account-id>.dkr.ecr.<region>.amazonaws.com/djambi-web`

- Rebuild environment in EB
  - Do this from the EB console for now.

### Update EB bundles

It is only necessary to update the EB bundle if the Docker image URL or other environment settings need to change.

- Edit `Dockerrun` file
  - For web, edit `web/Dockerrun.aws.json`
  - For API, edit `api/Dockerrun.aws.json`
  - For now, these just point to the ECR image to use and open a port.

- Zip bundle
  - Since we are using ECR to host our images, all we need to zip is the `Dockerrun.aws.json` file.

- Upload bundle to EB
  - For now, use the EB console to do this.
