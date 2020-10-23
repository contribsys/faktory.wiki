AWS can be a big, scary place. This page tries to demystify the process of creating and running your own Faktory service within AWS.

## Background

Faktory is a stateful database process (i.e. it contains your persistent job data) so your application will have **one** Faktory server instance combined with **many** Faktory worker instances. The worker instances are the language-specific processes which fetch and execute jobs from the Faktory server.

# Step 1 - Publish the Docker image

Faktory {OSS,Pro,Ent} all publish Docker images for each release. We're going to run the stock Docker image within ECS. To do this, we must copy the public Docker image to our private repository. See https://docs.aws.amazon.com/AmazonECS/latest/userguide/docker-basics.html. Replace all $ variables with your own setup.

Remember that none of this is set in stone. If you are already using ECS within AWS and have your own ECR, there's no need to create a new one.

1. `aws ecr create-repository --repository-name faktory-repo --region $REGION`
2. `docker tag contribsys/faktory:$VERSION $AWS_ACCOUNT_ID.dkr.ecr.$REGION.amazonaws.com/faktory-repo`
3. `aws ecr get-login-password | docker login --username AWS --password-stdin $AWS_ACCOUNT_ID.dkr.ecr.$REGION.amazonaws.com`
4. `docker push $AWS_ACCOUNT_ID.dkr.ecr.$REGION.amazonaws.com/faktory-repo`

# Step 2 - Create a Faktory Server

TBD