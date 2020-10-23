AWS can be a big, scary place. This page tries to demystify the process of creating and running your own Faktory service within AWS.

## Background

Faktory is a stateful database process (i.e. it contains your persistent job data) so your application will have **one** Faktory server instance combined with **many** Faktory worker instances. The worker instances are the language-specific processes which fetch and execute jobs from the Faktory server.

Faktory {OSS,Pro,Ent} all publish Docker images for each release. We're going to run the stock Docker image within ECS.

# Step 1 - Create a Faktory Server task

We need to create a task which configures all of the resources necessary for the Docker image to run. The task definition is quite complex and can be highly specific to your environment and specific application. See [[https://docs.aws.amazon.com/AmazonECS/latest/userguide/create-task-definition.html]]

1. Go to the AWS Console > ECS > Task definitions and select "Create a new Task Definition".
2. I'd recommend the Fargate task type so AWS will auto-select a proper EC2 instance type as your need grows.
3. Give it a name like `$APP-faktory-production`.
4. All pending job data must fit in RAM so tune the RAM based on expected scale carefully. This will depend on how many jobs you expect to be enqueued at once, the number of jobs scheduled to run in the future, failed jobs awaiting retry, etc. A small app might need 0.5GB/0.5vCPU, a large busy app might need 8GB/4vCPU.
5. Add a container:
  * To run Faktory OSS, you can use the image name `contribsys/faktory:latest`. For commercial users, you'll use `docker.contribsys.com/contribsys/faktory-{pro,ent}:latest`. Replace `latest` with a specific version if you want precise control. Commercial customers: you can use the [private repository authentication](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/private-auth.html) feature.
  * Add soft and hard memory limits based on your memory config above.
  * Map TCP ports 7419 and 7420.
  * Set container start/stop timeouts to 60 seconds.
* Attach an Amazon EFS persistent filesystem to `/var/lib/faktory` so that Faktory's datafile is persisted across reboots. A reboot can occur for good (e.g. an upgrade) or for bad (hardware error, bug, etc). If you want to make regular backups of your datafile, you can simply `cp` the `data/redis.db` file in a cron job.

Much of this setup overlaps heavily with the advice on the [Docker](Docker#setup) wiki page.


5. Mount an Amazon EFS volume to `/var/lib/faktory` within the container so the Redis datafile will persist. If your Faktory server is ever rebooted manually or due to hardware errors or instance migration, it should restart seamlessly with the latest datafile.

