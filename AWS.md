AWS can be a big, scary place. This page tries to demystify the process of creating and running your own Faktory service within AWS.

## Background

Faktory is a stateful database process (i.e. it contains your persistent job data) so your application will have **one** Faktory server instance combined with **many** Faktory worker instances. The worker instances are the language-specific processes which fetch and execute jobs from the Faktory server.

Faktory {OSS,Pro,Ent} all publish Docker images for each release. We're going to run the stock Docker image within ECS.

# Step 1 - Create a Faktory Server task

We need to create a task which configures all of the resources necessary for the Docker image to run. The task definition is quite complex and can be highly specific to your environment and specific application. See [[https://docs.aws.amazon.com/AmazonECS/latest/userguide/create-task-definition.html]]

1. Go to the AWS Console > ECS > Task definitions and select "Create a new Task Definition".
2. I'd recommend the Fargate task type so AWS will auto-select a proper EC2 instance type as your need grows.
3. Give it a name like `$APP-faktory-task`.
4. All pending job data must fit in RAM so tune the RAM based on expected scale carefully. This will depend on how many jobs you expect to be enqueued at once, the number of jobs scheduled to run in the future, failed jobs awaiting retry, etc. A small app might need 0.5GB/0.5vCPU, a large busy app might need 8GB/4vCPU.
5. Add a container:
  * To run Faktory OSS, you can use the image name `contribsys/faktory:latest`. For commercial users, you'll use `docker.contribsys.com/contribsys/faktory-{pro,ent}:latest`. Replace `latest` with a specific version if you want precise control. Commercial users: you can use the [private repository authentication](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/private-auth.html) feature with your credentials.
  * Add soft and hard memory limits based on your memory config above.
  * Map TCP ports 7419 and 7420.
  * Set container start/stop timeouts to 60 seconds.
  * Commercial users: configure your FAKTORY_LICENSE value using the container's environment variables.
* Mount a **persistent, read/write** filesystem to `/var/lib/faktory` so that Faktory's datafile is saved across reboots. A reboot can occur for good (e.g. an upgrade) or for bad (hardware error, bug, etc).
* Mount a read-only filesystem to `/etc/faktory` for Faktory's runtime configuration.

Much of this setup overlaps heavily with the advice on the [Docker](Docker#setup) wiki page.

# Step 2 - Create Faktory Cluster

Create a Cluster based on the task created above.

1. Go to ECS > Clusters > Create cluster.
2. Select `Networking only`.
3. Give it a name like `$APP-faktory-$ENVIRONMENT-cluster`.

# Step 3 - Run your Faktory task

1. In the cluster you just created, on the Tasks tab, click `Run new Task`.
2. Select Launch type `FARGATE`.
3. Select your Faktory task if it isn't already selected.
5. Number of tasks: **1**.
7. Configure your VPC/network as necessary.
8. On the next page, ensure you **do not** autoscale.
9. Create!

TBD

## Notes

### Backups

If you want to make regular backups of your datafile, you can mount the read/write filesystem above and `cp` the `data/redis.db` file in a cron job to an S3 bucket or some other storage. Keep in mind that Faktory's datafile is typically quite small because queues are meant to be empty most of the time. Only if you schedule a lot of jobs or have a lot of failed jobs will you see larger file sizes.

