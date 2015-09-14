Deploying complex applications can be daunting. This article describes how to setup a robust autoscaling environment on [Elastic Beanstalk](https://aws.amazon.com/elasticbeanstalk/) with [Docker](https://www.docker.com/). 

This combination is helpful for organizations looking to offload some of their ops work to managed services.

The benefits include:

- [Load balancing](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/using-features.managing.elb.html)
- [Auto scaling](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/using-features.managing.as.html)
- [High availablity & durability](https://aws.amazon.com/rds/details/multi-az/)
- [Automated backups](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithAutomatedBackups.html)
- [Health monitoring](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/using-features.healthstatus.html)
- [et al.](https://aws.amazon.com/elasticbeanstalk/)

Docker allows us to diverge from Elastic Beanstalk's [golden path](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/concepts.platforms.html) & supports complex apps built with any technology. 

- Ruby
- Node
- Python
- Elixir
- Go
- PHP
- etc...

All you need to do is ensure that a service is available at a given port inside the container&mdash; _typically port_ `80`

## Goals

- Produce a world class ecosystem for your app
- Establish immutable infrastructure
- Reduce configuration management complexity
- Empower engineers to control & manage app dependencies
- Simplify deployment
- Enable continuous delivery
- Lower operational overhead 
- Define a single canonical source for app & deployment configs&mdash; _i.e. the project's git repo_

## Disclaimer

This guide serves as a reference for our organization. We hope others might find it useful. __YMMV__

_While this strategy may seem intimidating to some, it is very simple to manage after setup._

## Dependencies 
 
> __NOTE__: _VirtualBox & Docker Toolbox are only required for OSX & Windows._

Install these tools before getting started.

- [VirtualBox](https://www.virtualbox.org/wiki/Downloads)
- [Docker Toolbox](https://www.docker.com/toolbox)
- [EB Command Line Interface](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/eb-cli3-install.html)

## Docker Initialization

> __NOTE__: _Only required for OSX & Windows._

Run [Docker Quickstart Terminal](https://docs.docker.com/mac/step_one/#step-3-verify-your-installation) & then configure other shells to work with Docker.

```sh
eval “$(docker-machine env default)”
```

## Docker Strategy

This setup adheres to the philosophy that containers are small role-based virtual machines rather than single process micro-services. With this approach, your containers promise to expose a service on a given port&mdash; _regardless of how many processes may be running under the hood._ This allows engineers to hide application complexity inside the container while exposing a simple interface to the outside. 

### Base Image

Use Phusion's [Passenger base image](https://github.com/phusion/passenger-docker) for Ruby, Python, & Node apps. For all other stacks, use Phusion's [general base image](https://github.com/phusion/baseimage-docker).

### Project Structure

The project should store the Docker configuration under `config/docker/ENVIRONMENT`&mdash; _We segment by environment because our development environment is also built with containers._

This is what a typical setup looks like.

```sh
|- config
   |- docker
     |- development        # dir to hold the dev config (topic for another day)
     |- production         # dir to hold the prod config (dockerfile & assets)
        |- .ssh            # dir to hold the deploy ssh keypair (not committed to git)
        |- boot.sh         # startup script run when the container starts
        |- Dockerfile      # main docker config
        |- logrotate       # config to ensure the apps logs are rotated
        |- nginx.conf      # nginx config for your app
        |- nginx_env.conf  # nginx config to preserve environment vars
```

## Docker Setup

### Deploy Keys

1. Create the directory to hold the keypair.

    ```sh
    mkdir -p config/docker/production/.ssh
    ```

1. Add `.ssh` to `.gitignore`. __Do not commit the deploy keypair!__

1. Create an SSH keypair for deploying the app.

    ```sh
    ssh-keygen -t rsa -b 4096 -C "deploy@example.com"
    ```

1. Add the public key to your git service provider.

  * [Github](https://developer.github.com/guides/managing-deploy-keys/)
  * [Bitbucket](https://confluence.atlassian.com/bitbucket/use-deployment-keys-294486051.html)
  * [Gitlab](http://doc.gitlab.com/ce/ssh/README.html)

### Dockerfile

A [Dockerfile](https://docs.docker.com/reference/builder/) describes the image definition.
It includes all system level dependencies that your application requires. 

Here's an example for a Rails app.

```dockerfile
FROM phusion/passenger-ruby22:0.9.17
MAINTAINER Nathan Hopkins <nhopkins@example.com>

# set environment variables
ENV app_name=example

# use baseimage-docker’s init process
CMD [“/sbin/my_init”]

# add boot script
ADD boot.sh /etc/my_init.d/boot.sh

# setup logrotate
ADD logrotate /etc/logrotate.d/${app_name}

# add deploy keys
ADD .ssh/${app_name} /home/app/.ssh/id_rsa
ADD .ssh/${app_name}.pub /home/app/.ssh/id_rsa.pub
RUN chmod 600 /home/app/.ssh/id_rsa &&\
 chmod 644 /home/app/.ssh/id_rsa.pub &&\
 chown -R app:app /home/app/.ssh
RUN echo $(ssh-keyscan -H github.com) >> /home/app/.ssh/known_hosts &&\
  echo $(ssh-keyscan -H bitbucket.org) >> /home/app/.ssh/known_hosts &&\
  echo $(ssh-keyscan -H gitlab.com) >> /home/app/.ssh/known_hosts

# setup nginx
RUN rm -f /etc/service/nginx/down &&\
  rm /etc/nginx/sites-enabled/default
ADD nginx.conf /etc/nginx/sites-enabled/${app_name}.conf
ADD nginx_env.conf /etc/nginx/main.d/env.conf

RUN /etc/my_init.d/boot.sh

# clean up when done
RUN apt-get clean && rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*
``` 

### Assets

Assets are files that get copied into the image. 

#### Deploy Keys

> __NOTE__: _Deploy keys are bundled with the image. This poses a small security risk._

> __TODO__: _Look into injecting deploy keys at container startup._

The deploy keys we created earlier are copied into `/home/app/.ssh`&mdash;
_This allows container instances to clone your app's git repository._

#### boot.sh

This script is copied to `/etc/my_init.d/boot.sh`&mdash; _It gets executed whenever the container starts._

It's reserved for application setup tasks like:

- cloning the repo
- creating log dirs
- running bundler _(for rails apps)_
- etc...

Here's an example for a Rails app.

```sh
#!/bin/sh

repo=”git@github.com:hopsoft/example.git”
dir=”/home/app/example”
logfile=”/var/log/example.log”

touch “$logfile”
chown -R app:app “$logfile”

mkdir -p /var/log/nginx/
chown -R www-data:adm /var/log/nginx/

su - app <<EOF
if [ -d “$dir” ]; then
 cd “$dir”
 git reset — hard
 git clean -fd .
 su app git checkout master
 git pull
 git checkout master
 git pull
 git reset — hard “origin/master”
else
 git clone “$repo” “$dir”
 cd “$dir”
 git checkout master
fi

/usr/local/bin/bundle --deployment
/usr/local/bin/bundle clean --force
RAILS_ENV=production /usr/local/bin/bundle exec rake assets:clobber
RAILS_ENV=production /usr/local/bin/bundle exec rake assets:precompile
EOF

chown -R app:app “$dir”
```

#### logrotate

This file is copied to `/etc/logrotate.d/APP_NAME`&mdash; _It ensures your logs don't grow too large._

Here's an example.

```logrotate
/var/log/example.log {
 missingok
 rotate 30
 compress
 notifempty
 copytruncate
 su app app
}
```

Configure the application to write logs to `/var/log/APP_NAME.log`&mdash;
_This preps us for easy setup of [publishing logs to S3](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/using-features.logging.html#using-features.loggingS3.env)._

#### nginx.conf

This is file is copied to `/etc/nginx/sites-enabled/APP_NAME.conf`&mdash; _It serves as the main nginx configuration for the app._

Here's an example for a Rails app.

```nginx
server {
 listen 80 default_server;
 server_name example.com;
 root /home/app/example/public;
 passenger_enabled on;
 passenger_user app;
 passenger_ruby /usr/bin/ruby2.2;
 passenger_app_env production;
}
```

#### nginx_env.conf

This file is copied to `/etc/nginx/main.d/env.conf`&mdash; _It [sets/preserves environment variables](http://nginx.org/en/docs/ngx_core_module.html#env) for the app proxied behind nginx._

Here's an example.

```nginx
env SECRET_KEY_BASE;
env DB_USERNAME;
env DB_PASSWORD;
```
## Manage the Docker Image

Remember that the image acts as a [role-based virtual machine](#docker-strategy).
_It only needs to be updated when low level application dependencies change._

1. Build the image

    ```sh
    docker build -t company_name/example config/docker/production
    ```

1. Test the image

    > __NOTE__: _You may need to simulate "production" database, memcached, & redis instances that the container can use._

    ```sh
    docker run -i -t -p 3000:80 company_name/example bash
    /etc/my_init.d/boot.sh
    ```

    Once inside a running container, Rails apps can be tested like so:

    ```sh
    su - app
    cd /home/app/example
    bundle exec rails c production
    bundle exec passenger start -e production
    ```

1. Create a private repository on [Docker Hub](https://hub.docker.com/)

1. Push the image to Docker Hub

    > __NOTE__: _The image must be pushed to Docker Hub whenever it is updated._ 

    ```sh
    docker login
    docker push company_name/example
    ```

## AWS Setup

![Elastic Beanstalk + Docker](https://hopsoft.github.io/relay/images/eb-docker.png)

This deployment configuration primarily uses the following AWS services:

- [S3](https://aws.amazon.com/s3/)
- [RDS](https://aws.amazon.com/rds/)
- [ElastiCache](https://aws.amazon.com/elasticache/)
- [Elastic Beanstalk](https://aws.amazon.com/elasticbeanstalk/)

### Save Docker Hub credentials to S3

> __INFO__: _[Read about using private Docker repos with Elastic Beanstalk](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/create_deploy_docker_image.html#docker-singlecontainer-dockerrun-privaterepo)._

We need to make our Docker Hub credentials available to Elastic Beanstalk, so automated deployments can pull the image from the private repository. 

1. Create an S3 bucket to hold Docker assets for your organization&mdash; _we use_ `COMPANY_NAME-docker`

1. Login to Docker

    ```sh
    docker login
    ```

1. Upload the local credentials file `~/.docker/config.json` to the S3 bucket `COMPANY_NAME-docker/.docker/config.json`

  Unfortunately, Elastic Beanstalk uses an older version of this file named `.dockercfg.json`
  The formats are slightly different. You can [read about the differences here](https://stackoverflow.com/questions/31395904/deploy-image-to-aws-elastic-beanstalk-from-private-docker-repo#answer-31632254). For now, you’ll need to manually create `.dockercfg.json` & upload it to the S3 bucket `COMPANY_NAME-docker/.dockercfg.json` 

### Setup supporting AWS services

1. Create an [RDS instance](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/create_deploy_Ruby.rds.html) for your database&mdash; _take note of connectivity info e.g. uri, credentials, etc..._

  > __NOTE__: _You can optionally create an RDS instance when creating the [Elastic Beanstalk web server environment](#web-server-environment)&mdash; this removes the headache of managing security groups etc..._

1. Create [ElastiCache instances](https://docs.aws.amazon.com/AmazonElastiCache/latest/UserGuide/SelectEngine.html) for Memcached & Redis&mdash; _take note of connectivity info e.g. uri, etc..._

### Setup the Elastic Beanstalk environment

1. Create a [Dockerrun.aws.json](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/create_deploy_docker_image.html#create_deploy_docker_image_dockerrun) file

    ```sh
    eb init
    vim Dockerrun.aws.json
    ```

    Here's an example.

    ```json
    {
     "AWSEBDockerrunVersion": "1",
     "Authentication": {
       "Bucket": "COMPANY_NAME-docker",
       "Key": ".dockercfg.json"
     },
     "Image": {
        "Name": "COMPANY_NAME/APP_NAME",
        "Update": "true"
      },
     "Ports": [
       {
         "ContainerPort": "80"
       }
     ],
     "Logging": "/var/log"
    }
    ```

    The `Authentication` section refers to the [Docker Hub credentials that were saved to S3](save-docker-hub-credentials-to-s3).

    The `Image` section refers to the [Docker image that was pushed to Docker Hub](manage-the-docker-image).


#### Web Server Environment

1. Choose Docker & Load balancing, autoscaling

    ![Create Environment](https://hopsoft.github.io/relay/images/eb-create-environment.png)

1. Select your local [Dockerrun.aws.json](#setup-the-elastic-beanstalk-environment) file for the application version

    ![Create Application](https://hopsoft.github.io/relay/images/eb-create-application.png)

1. Set the appropriate environment name

    ![Environment Info](https://hopsoft.github.io/relay/images/eb-environment-info.png)

1. Complete the configuration details

    > __NOTE__: _There are several options beyond the scope of this article._

    We typically configure the following:

    - EC2 keypair to allow SSH
    - Rolling updates
    - Health check
    - Cross zone load balancing
    - Enhanced health reporting
    - 16 GB root volume   

1. Complete the Elastic Beanstalk wizard & launch

    > __NOTE__: _You will encounter additional AWS features like security groups etc... These topics are beyond the scope of this article._

    The container will not start properly the first time. __Don't panic.__

1. Setup environment variables

    > __NOTE__: _Elastic Beanstalk provides RDS credentials_ `RDS_USERNAME` _&_ `RDS_PASSWORD` _if you setup the database through the EB wizard._

    ![Configuration](https://hopsoft.github.io/relay/images/eb-configuration.png)

    We typically configure the following:

    - `DB_USERNAME`
    - `DB_PASSWORD`
    - etc...

1. Deploy with the Elastic Beanstalk CLI

    > __NOTE__: _Environment variables are only passed to the Docker container when deploying via the CLI._
    
    ```sh
    eb deploy
    ```

    It may take several iterations as you bootstrap the environment & deployment process.
    e.g. Setting environment variables, updating configs, fixing security groups etc...

#### Worker Environment

Setting up a typical Elastic Beanstalk worker environment is optional because Docker provides the flexibility to configure background workers in the container. This strategy reduces complexity & saves money.