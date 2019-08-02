# Setup
## Steps to create React App protected by Shibboleth with OAuth 2 Connect
1. Create configuration in as-aws-test(prod) to create Cognito User Pool utilizing terraform-aws-cognito module
2. Create configuration in as-aws-test(prod) to create ACM utilizing terraform-aws-acm-certificate module
3. Create configuration in as-aws-test(prod) to create Cloudfront utilizing terraform-aws-cloudfront-distribution module
4. Create configuration in as-aws-test(prod) to create Domain alias utilizing terraform-aws-alias module
5. Register the application to Shibboleth IDP by contacting Shibboleth service manager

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

## Create configuration in as-aws-test(prod) to create ACM utilizing terraform-aws-acm-certificate module

Note that the certificate should be created in both us-east-1 and us-east-2 region. 

Sample terraform.tfvars for us-east-2

```
terragrunt = {
  include {
    path = "${find_in_parent_folders()}"
  }

  terraform {
    source = "git::git@github.com:techservicesillinois/terraform-aws-acm-certificate.git//?ref=v1.0.2"
  }
}

hostname = "directory-editor-tf"

tags = {
  environment = "test", 
  owner = "Scrum Team D" 
}
```

Sample terraform.tfvars to create a certificate in us-east-1. Note that create_route53_record is set false because a certificate in us-east-2 already created route53 record. 

```
terragrunt = {
  include {
    path = "${find_in_parent_folders()}"
  }

  terraform {
    source = "git::git@github.com:techservicesillinois/terraform-aws-acm-certificate.git//?ref=v1.0.2"
  }
}

hostname = "directory-editor-tf"

create_route53_record = false

tags = {
  environment = "test", 
  owner = "Scrum Team D" 
}

```

## Create configuration in as-aws-test(prod) to create Cloudfront utilizing terraform-aws-cloudfront-distribution module

Sample terraform.tfvars. Note the value of certificate_arn should be from the certificate we created in us-east-1 at the step above.

```
terragrunt = {
  include {
    path = "${find_in_parent_folders()}"
  }

  terraform {
    source = "git::git@github.com:techservicesillinois/terraform-aws-cloudfront-distribution.git//?ref=v1.0.0"
  }
}

aliases = [ "directory-editor-tf.as-test.techservices.illinois.edu"]
name    = "directory-editor-tf"
certificate_arn = "arn:aws:acm:us-east-1:224588347132:certificate/40d3352c-3e80-402f-b656-3c474a1b53f8"
hostname = "directory-editor-tf.as-test.techservices.illinois.edu"


# This TTL are for testing only
# TTL values
default_ttl = 0
max_ttl = 0
min_ttl = 0
```

## Create configuration in as-aws-test(prod) to create Domain alias utilizing terraform-aws-alias module

Example terraform.tfvars. Note cloudfront_domain can be found from the cloudfront AWS console created at the above step and zone_id is set by default 'Z2FDTNDATAQYW2', which is the HostedZoneId for cloudfront distribution. 
  
```
terragrunt = {
  include {
    path = "${find_in_parent_folders()}"
  }

  terraform {
    source = "git::git@github.com:techservicesillinois/terraform-aws-alias.git//?ref=v1.0.0"
  }
}

hostname = "directory-editor-tf"
domain   = "as-test.techservices.illinois.edu"
cloudfront_domain = "d355upuvdmfom8.cloudfront.net"

```

## Register the application to Shibboleth IDP by contacting Shibboleth service manager

Currently, registering the application to the Shibboleth IDP is done manually by the Shibboleth service manager. Please make sure to provide the below details when you request the application to register.

Sample identity provider details

```
provider_details = {
  authorize_scopes = "openid profile email"
  client_id        = "directory-editor-tf"
  client_secret    = "secret"
  attributes_request_method = "POST"
  oidc_issuer      = "https://shibboleth-test.techservices.illinois.edu"
}
```