# Setup
## Steps to create React App protected by Shibboleth with OAuth 2 Connect
1. Create configuration in as-aws-test(prod) to create Cognito User Pool utilizing terraform-aws-cognito module
2. Provide your locustfile.py config
3. Upload locustfile.py to S3 bucket
4. Add custom role for task definition for S3 access
5. Modules to run 
* cognito
* cloudfront
* alias
* acm
6. Register the application to Shibboleth IDP by contacting Shibboleth service manager

## Create configuration in as-aws-test(prod) to create Cognito User Pool utilizing terraform-aws-cognito module

Create terraform.tfvars in as-aws-test (prod). Note that the content of federation settings need to be communicated with Shibboleth service admin. Sample terraform.tfvars is below.

```
terragrunt = {
  include {
    path = "${find_in_parent_folders()}"
  }

  terraform {
    source = "git::git@github.com:techservicesillinois/terraform-aws-cognito.git//?ref=v1.0.0"
  }
}

name = "directory-editor-tf"

##########################################################################
# App client settings
##########################################################################

client_name = "directory-editor-tf"

allowed_oauth_flows = [
  "code"
]

allowed_oauth_scopes = [
  "email", 
  "openid", 
  "profile"
]

callback_urls = [
  "http://localhost:3000"
]

supported_identity_providers = [
  "shibboleth-test"
]

domain_name = "directory-editor-tf"

resource_server_identifier = "https://directory-editor.as-test.techservices.illinois.edu"
resource_server_name = "directory-editor-tf"

resource_server_scope = [
  {
    scope_name = "read"
    scope_description = "Read scope"
  },
  {
    scope_name = "write"
    scope_description = "Write scope"
  }
] 

##########################################################################
# Federation settings
##########################################################################

provider_name = "shibboleth-test"
provider_type = "OIDC"

provider_details = {
  authorize_scopes = "openid profile email"
  client_id        = "directory-editor-tf"
  client_secret    = "secret"
  attributes_request_method = "POST"
  oidc_issuer      = "https://shibboleth-test.techservices.illinois.edu"
}

attribute_mapping = {
  profile  = "preferred_username",
  mail     = "email",
  username = "sub"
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