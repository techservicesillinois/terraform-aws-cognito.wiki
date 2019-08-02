# Setup
## Steps to create React App protected by Shibboleth with OAuth 2 Connect
1. Create configuration in as-aws-test(prod) to launch Locust as a Fargate service utilizing terraform-aws-ecs-service module. 
2. Provide your locustfile.py config
3. Upload locustfile.py to S3 bucket
4. Add custom role for task definition for S3 access
5. 


## Create configuration in as-aws-test(prod) to launch Locust as a Fargate service utilizing terraform-aws-ecs-service module

Create terraform.tfvars and containers.json in as-aws-test (prod). Note two environment variables in containers.json need to be provided. 

One is the URL of the host that we will perform a load testing against and the other is the S3 bucket path that stores locustfile.py. 

Sample containers.json is below and note that we provide environment variables in the file.

```
[{
  "name": "locust",
  "image": "224588347132.dkr.ecr.us-east-2.amazonaws.com/locust:latest",
  "portMappings": [
    {
      "containerPort": 8089,
      "protocol": "tcp"
    }
  ],
  "logConfiguration": {
    "logDriver": "awslogs",
    "options": {
      "awslogs-group": "/service/cis",
      "awslogs-region": "us-east-2",
      "awslogs-stream-prefix": "cisapp1-performance"
    }
  },
  "environment" : [
    { "name" : "LOCUST_TARGET", "value" : "https://courses.as-test.techservices.illinois.edu/cisapp" },
    { "name" : "LOCUST_CONFIG_PATH", "value" : "cis-test-illinois/public/locust/cisapp1/locustfile.py" }
  ]
}]

```

Sample terraform.tfvars

```
terragrunt = {
  include {
    path = "${find_in_parent_folders()}"
  }

  terraform {
    source = "git@github.com:techservicesillinois/terraform-aws-ecs-service?ref=v1.0.0"
  }
}

# Service Name
name = "cisapp1-performance"
cluster = "cis"

#   Load balancer configuration.
load_balancer {
  name               = "public2"
  port               = "443"
  container_name     = "locust"
  container_port     = "8089"
  host_header        = "performance.as-test.techservices.illinois.edu"
  path_pattern       = "/*"
}

alias {
    domain   = "as-test.techservices.illinois.edu"
    hostname = "performance"
    lb_name  = "public2"
}

#   Network configuration; services deployed in Fargate normally private subnets.
network_configuration {
  vpc                  = "techservicesastest2-vpc"
  tier                 = "public"
  assign_public_ip     = "true"
}

health_check {
  healthy_threshold   = "5"
  unhealthy_threshold = "2"
  interval            = "30"
  matcher             = "200,302"
  path                = "/"
  port                = "8089"
  protocol            = "HTTP"
  timeout             = "5"
}

task_definition {
  cpu    = "1024"
  memory = "2048"
  task_role_arn = "arn:aws:iam::224588347132:role/cisFgBatchS3Access"
}
```


## Write your locustfile.py config
Use the Locust documentation to learn how to write locust configuration file at https://docs.locust.io/en/stable/.

Sample locustfile.py at https://docs.locust.io/en/stable/quickstart.html#example-locustfile-py

```
from locust import HttpLocust, TaskSet

def login(l):
    l.client.post("/login", {"username":"ellen_key", "password":"education"})

def logout(l):
    l.client.post("/logout", {"username":"ellen_key", "password":"education"})

def index(l):
    l.client.get("/")

def profile(l):
    l.client.get("/profile")

class UserBehavior(TaskSet):
    tasks = {index: 2, profile: 1}

    def on_start(self):
        login(self)

    def on_stop(self):
        logout(self)

class WebsiteUser(HttpLocust):
    task_set = UserBehavior
    min_wait = 5000
    max_wait = 9000
```


## Upload locustfile.py to S3 bucket directory
You need to upload the locustfile.py to a S3 bucket. Note that the locust config file need to be named `locustfile.py` and it has to be the only file in the directory.   


Example locustfile.py in S3 bucket  
```
s3://cis-test-illinois/public/locust/cisapp1/locustfile.py
```

Example of above locustfile.py as environment variable in containers.json
```
LOCUST_CONFIG_PATH", "value" : "cis-test-illinois/public/locust/cisapp1/locustfile.py
```

## Add custom role for task definition for S3 access

Example role is added to the task_definition block in terraform.tfvars. If you need a further assistance, please contact Cloud Migration team.

```
task_definition {
  cpu    = "1024"
  memory = "2048"
  task_role_arn = "arn:aws:iam::224588347132:role/cisFgBatchS3Access"
}
```