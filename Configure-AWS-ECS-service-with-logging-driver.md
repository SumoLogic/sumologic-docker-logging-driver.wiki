Step by step guide to setup ECS running with sumologic-docker-logging-driver

# Prerequisite
* an AWS account can deploy the ECS cluster
* a SumoLogic account with a HTTP source created. In the following paragraphs, will use a demo source of `https://collectors.sumologic.com/receiver/v1/http/ZaVnC4dhaV03aUiLjdtpkjiYTHLoN3v3L_tvpiNyrFA8eQvTgT9jaalt2gnuojR6LjVwAU7RUDtr72UQsKEMCC2JeJtyMOMhgdI4Haz-z4Z_sL7GLhV5Bg==`, you should replace it with the URL of your HTTP source

# Create Task Definition
Login to the AWS console, and click "EC2 Container Service"
[[images/ecs/ecs-service.png]]
<<<<<<< HEAD
And then click "Task Definitions" on the sidebar and then "Create new Task Definition"
[[images/ecs/task-def.png]]
Using "Configure via JSON" since we cannot pick up sumolgoic driver on ECS UI
[[images/ecs/json-config.png]]
Use following json to define your task (This is a sample for just printing on console. you can modify to the real task you want to do. And be notice the line wrapper if you directly copy from below)
```json
{
    "family": "my-task",
    "containerDefinitions": [
        {
            "name": "hello",
            "image": "ubuntu:latest",
            "cpu": 100,
            "memory": 512,
            "essential": true,
            "entryPoint": [
                "sh",
                "-c"
            ],
            "command": [
                "for i in `seq 1 100`; do echo 'Hello world';sleep 1; done"
            ],
            "logConfiguration": {
                "logDriver": "sumologic",
                "options": {
                    "sumo-url": "https://collectors.sumologic.com/receiver/v1/http/ZaVnC4dhaV03aUiLjdtpkjiYTHLoN3v3L_tvpiNyrFA8eQvTgT9jaalt2gnuojR6LVwAU7RUDtr72UQsKEMCC2JeJtyMOMhgdI4Haz-z4Z_sL7GLhV5Bg=="
                }
            }
        }
    ]
}
```
__NOTE :__ if you see some error about 'CSRF' when saving the task definition, you may need to refresh your browser. It's a known UI bug of ECS.
=======
>>>>>>> 9af5c42e20b9cf247eebd44babbaf0c2cfe923b5

# Create ECS Cluster
Now we can create the cluster running the task. Click the "Clusters" on sidebar and "Create Cluster"
[[images/ecs/create-cluster.png]]
And then in the creating UI, configure the cluster settings as you wish.

# Create Container AMI
Since current latest AMI from Amazon (ECS-Optimized Amazon Linux AMI 2017.03.g) is still not support plugin style logging driver, we need to create a container AMI from other Linux distributions. As an example, we will create a CentOS based AMI.

## 1. Create an EC2 instance from AWS Marketplace
A free tier instance is enough, make sure there are enough storage space for installing all stuff (15G or larger)
[[images/ecs/centos.png]]

## 2. SSH to instance and do necessary configurations
### Install latest Docker CE
Instruction: https://docs.docker.com/engine/installation/linux/docker-ce/centos/
After installation, make sure Docker remote API version is 1.29 or higher:
```bash
$ sudo docker version
Client:
 Version:      17.09.0-ce
 API version:  1.32
 Go version:   go1.8.3
 Git commit:   afdb6d4
 Built:        Tue Sep 26 22:41:23 2017
 OS/Arch:      linux/amd64

Server:
 Version:      17.09.0-ce
 API version:  1.32 (minimum version 1.12)
 Go version:   go1.8.3
 Git commit:   afdb6d4
 Built:        Tue Sep 26 22:42:49 2017
 OS/Arch:      linux/amd64
 Experimental: false
 ```

### Install sumologic-docker-logging-driver
Instruction: https://github.com/SumoLogic/sumologic-docker-logging-driver
Make sure using sumologic as the alias
```bash
$ sudo docker plugin ls
ID                  NAME                DESCRIPTION                 ENABLED
1b173ac2700b        sumologic:latest    Sumo Logic logging driver   true
```

### Install ECS agent
Instruction: http://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs-agent-install.html
Follow the section "To install the Amazon ECS container agent on a non-Amazon Linux EC2 instance"
The only different is when creating `/etc/ecs/ecs.config`, add `"sumologic"` into the `ECS_AVAILABLE_LOGGING_DRIVERS` line and also use your cluster name as `ECS_CLUSTER`

```bash
$ sudo sh -c "echo 'net.ipv4.conf.all.route_localnet = 1' >> /etc/sysctl.conf"
$ sudo sysctl -p /etc/sysctl.conf
net.ipv4.conf.all.route_localnet = 1
$ sudo iptables -t nat -A PREROUTING -p tcp -d 169.254.170.2 --dport 80 -j DNAT --to-destination 127.0.0.1:51679
$ sudo iptables -t nat -A OUTPUT -d 169.254.170.2 -p tcp -m tcp --dport 80 -j REDIRECT --to-ports 51679
$ sudo sh -c 'iptables-save > /etc/sysconfig/iptables'
$ sudo mkdir -p /etc/ecs && sudo touch /etc/ecs/ecs.config
$ sudo vi /etc/ecs/ecs.config
$ cat /etc/ecs/ecs.config
ECS_DATADIR=/data
ECS_ENABLE_TASK_IAM_ROLE=true
ECS_ENABLE_TASK_IAM_ROLE_NETWORK_HOST=true
ECS_LOGFILE=/log/ecs-agent.log
ECS_AVAILABLE_LOGGING_DRIVERS=["json-file","awslogs","sumologic"]
ECS_LOGLEVEL=info
ECS_CLUSTER=sumo-ecs-demo
$ sudo docker run --name ecs-agent \
 --detach=true \
 --restart=on-failure:10 \
 --volume=/var/run:/var/run \
 --volume=/var/log/ecs/:/log:Z \
 --volume=/var/lib/ecs/data:/data:Z \
 --volume=/etc/ecs:/etc/ecs \
 --net=host \
 --env-file=/etc/ecs/ecs.config \
 --restart unless-stopped \
 --privileged \
 amazon/amazon-ecs-agent:latest
Unable to find image 'amazon/amazon-ecs-agent:latest' locally
latest: Pulling from amazon/amazon-ecs-agent
aa6f84f4c327: Pull complete
74eaa51f665a: Pull complete
56e2a201a5fe: Pull complete
ff98a25d8a94: Pull complete
dd91667d1760: Pull complete
93f31231428d: Pull complete
Digest: sha256:422acfca9fde4044bb09cd4899d77311798cf5a7a7ca714ceab791dc8943b0c3
Status: Downloaded newer image for amazon/amazon-ecs-agent:latest
749a2ae127b800005c7a218876c1b3e1768d30bdf99d1e8f928b8bc8225ad084
```
If everything goes fine, you will be able to see the new instance registered in ECS cluster:
[[images/ecs/new-ins.png]] 
And you can drain the old instance(s) created with Amazon AMI
