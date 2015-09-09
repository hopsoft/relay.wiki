Deploying complex applications can be daunting. This article describes how to setup a robust autoscaling environment on [Elastic Beanstalk](https://aws.amazon.com/elasticbeanstalk/) with [Docker](https://www.docker.com/) for your sophisticated apps. 

This combination is helpful for organizations that want to offload some of their ops work to managed services.

Some of the benefits include:

- [Load balancing](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/using-features.managing.elb.html)
- [Auto scaling](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/using-features.managing.as.html)
- [High availablity & durability](https://aws.amazon.com/rds/details/multi-az/)
- [Automated backups](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithAutomatedBackups.html)
- [Health monitoring](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/using-features.healthstatus.html)
- [et al.](https://aws.amazon.com/elasticbeanstalk/)

Docker allows us to diverge from Elastic Beanstalk's [golden path](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/concepts.platforms.html), and supports complex apps built with any technology. Ruby on Rails, Node, Python, Elixir, Go, etc...

## Goals

- Establish immutable infrastructure
- Reduce configuration management complexity
- Empower engineers to manage app dependencies
- Simplify deployment
- Enable continuous delivery
- Lower operational overhead 
- Define a single canonical source for app & deployment configs&mdash; _i.e. the project's git repo_