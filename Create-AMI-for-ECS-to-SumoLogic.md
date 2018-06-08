# How to create an AWS AMI to deliver log to SumoLogic from AWS ECS cluster

## Intention

When using AWS ECS, AWS suggests to use [ECS optimized AMI](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs-optimized_AMI.html) to build the cluster. The problem is a [Docker Engine fix](https://github.com/moby/moby/pull/36306) on 18.03.0-ce is required to install any logging driver plugin in docker daemon. But when this post is written (June, 2018), the ECS optimized AMI is still using docker engine version 17.12.1-ce. Thus we need to create a customized AMI for building the cluster for shipping the log to SumoLogic.

## Create EC2 instance as template

### OS install

We will use [Core OS latest stable version](https://coreos.com/os/docs/latest/booting-on-ec2.html) for this walkthrough, but you can also use any Linux distribute supporting latest Docker engine as well.

[[images/ecs/coreos-pick.png]]
*Figure 1 - pick the latest stable with HVM in your region*

