# AWS Architecture and Deployment

## Architecture

The API and web server are each separate Elastic Beanstalk (EB) applications using Docker images stored in Amazon's Elastic Container Repository (ECR).

The database is hosted in Amazon's Relational Database Service (RDS). The database Docker image is only used for local development.

## Deployment

### Update API or web images

If there is any code change to the API or web client, or a new resource for the web server, a new image for that service is required.

- Create API docker image
  - Navigate to root of repository.
  - `docker build -t apex-api -f api/api.host/Dockerfile .`

- Authenticate Docker CLI with AWS
  - `Invoke-Expression -Command (aws ecr get-login --no-include-email --profile <local profile name>)`
  - This will authenticate Docker CLI for 12 hours.
  - (`aws ecr get-login --no-include-email` will get a Docker CLI command to authenticate. The outer Powershell command will invoke the result of its argument.)
  - (Make sure you have a local profile setup for AWS authentication.)

- Tag image with ECR repository name.
  - `docker tag apex-api:latest <amazon-account-id>.dkr.ecr.<region>.amazonaws.com/apex-api`

- Push image to ECR
  - `docker push <amazon-account-id>.dkr.ecr.<region>.amazonaws.com/apex-api`

- Rebuild environment in EB
  - Do this from the EB console for now.

### Update EB bundles

It is only necessary to update the EB bundle if the Docker image URL or other environment settings need to change.

- Edit `Dockerrun` file
  - For API, edit `api/Dockerrun.aws.json`
  - For now, these just point to the ECR image to use and open a port.

- Zip bundle
  - Since we are using ECR to host our images, all we need to zip is the `Dockerrun.aws.json` file.

- Upload bundle to EB
  - For now, use the EB console to do this.
