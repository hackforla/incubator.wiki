The following documentation is a comprehensive list of steps to deploy incubator. The documentation includes:
1. Software Installation Instructions 
2. Instructions to set up Incubator environment
3. Using Terraform to deploy to Incubator
4. Starting your own incubator
5. Instructions for setting up Terragrunt # LEGACY

## Installation Instructions

### 1. Installing AWS CLI version 2
Find your corresponding platform here
https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html and make sure to install CLI Version 2. 

Confirm aws installation with `aws --version`. 

```sh
aws --version
<< aws-cli/2.13.27
```


### 2. Setting up the AWS CLI with Hack for LA credentials
1. Sign in to the [AWS console](https://us-east-2.signin.aws.amazon.com) and create an Acess Key for your user following [these instructions](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html#Using_CreateAccessKey). Copy these keys for the next step. If you do not have an AWS account yet or receive an error when trying to create the key, reach out in the # ops slack channel for help. In these cases someone needs to make an account and give you the correct permissions before you can continue.
2. Run the following command which will prompt you to fill in the Access Key and Secret Access Key that was copied from the previous step.
```
aws configure --profile hfla-incubator
```

```
//response
AWS Access Key ID [None]: <insert access key id>
AWS Secret Access Key [None]: <insert secret accesskey>
Default Region Name [None]: us-west-2
Default output format [None]: <press Enter for a default output>
```
3. Verify with `aws sts --profile hfla-incubator get-caller-identity`

You should see a response that looks like this:
```
{
    "UserId": "ABCDEFGH12345",
    "Account": "1234567891011",
    "Arn": "arn:aws:iam::1234568791011:user/user@email.com"
}
```

### 3. Installing Terraform
The latest Terraform won't apply for incubator applications, instead Terraform version `0.15.1` needs to be installed. This assumes a package manager like [Homebrew](https://brew.sh/) is installed. 

#### Homebrew (OSX/Linux)
```
brew update
brew install terraform@0.15.1
``` 

#### Apt-get (Linux)
```
sudo apt-get update
sudo apt-get install terraform=0.15.1
```

Confirm installation with `terraform --version`. 

```
terraform --version
<< Terraform v0.15.1
<< on linux_amd64
```

## Setting up Incubator environment

### 1.) Clone the repo
Clone the incubator repo from here https://github.com/hackforla/incubator using preferred method. 
```
git clone https://github.com/hackforla/incubator
```
### 2.) Set AWS_PROFILE variable

```
export AWS_PROFILE=hfla-incubator
```

### 3.) Verify everything is ready for you to be able to develop your desired project with Terraform by running the following 3 commands:
```
cd terraform-incubator/{project}/{environment}
terraform init
terraform plan
```
You should get a response from the terraform plan that looks like this:
<img width="807" alt="Screenshot 2024-01-21 at 3 15 52 PM" src="https://github.com/hackforla/incubator/assets/56799434/4f701a5b-ef1b-4744-ac94-e7b595bf23e6">

If you do, you're ready to develop. If you get an Error, post it in the # ops slack channel and ask for help. The error may be simply that your AWS Profile doesn't have the right permissions for the project you're working on which we're working on fixing across the board.


## LEGACY Instructions for working with Terragrunt -- most people can skip this.
We're still in the process of [migrating projects from Terragrunt to Terraform](https://github.com/hackforla/incubator/issues/20). If you need to work with the old configuration for whatever reason, there are extra configuration steps that you'll need to follow to get set up. 
### 4. Installing Terragrunt 

#### Homebrew (OSX/Linux)
https://terragrunt.gruntwork.io/docs/getting-started/install/

```
brew update
brew install terragrunt
``` 

Confirm installation with `terragrunt --version`
```sh
terragrunt --version
terragrunt version v0.32.1
```
## Project HCL 
Every project will own their own `project.hcl` file, in their devops 1password vault.

When they want to do deployment with it, the team's ops delegate will share it with the vault "Ops-project hcl files"

It should have a name similar to this: `ctj_project.hcl - last updated 2022-07-20`

After it's used by the ops team, it should be deleted from the ops team members local machine.

## Project.hcl template
```hcl
locals {
  // General Variables
  project_name = "project-name-here"
  environment  = "stage"

  // ALB
  aws_managed_dns = false
  host_names      = [""]
  path_patterns   = ["/*"] 

  // ECS
  application_type = "fullstack"
  launch_type      = "FARGATE"

  // RDS (Database)
  postgres_database = {
    // no RDS credentials here
    // this is only for creating a new db 
  }

  // Container variables
  container_image   = "035866691871.dkr.ecr.us-west-2.amazonaws.com/civictechjobs-fullstack-stage:latest" 
  desired_count     = 1
  container_port    = 8000 // should match server used by application 
  container_memory  = 512
  container_cpu     = 256
  health_check_path = "/"

  container_env_vars = {
    // key : value 
    // any env variables necessary for the docker container_image
    // RDS info here
  }
}
```

## Using Terragrunt to deploy to Incubator

### Setup Incubator Project Directories

Under `/incubator`, select the corresponding environment to deploy to. For example, to deploy a Django application into Hack For LA's AWS account within a `dev` environment, one should create a
`incubator/project-dev/django-application-example` directory for the codebase. 

### Configure `project.hcl`

`project.hcl` helps provide environmental variables and configuration for the incubator deployed application. This file will have aspects such as the host_names, container settings, and health checks url routes. 

There should also be a `terragrunt.hcl` within the directory as well, but it doesn't need to be configured. This file will will copy the Terraform configurations specified by the source parameter, along with any files in the
working directory, into a temporary folder, and execute Terraform commands in that folder.

### Deploy with Terragrunt

```console
terragrunt init
terragrunt plan
terragrunt apply
```

After `apply` one can examine AWS ECS console for activity. 

To remove application from AWS ECS:
```console
terragrunt destroy
```

## Requirements for setting your own Incubator

1. AWS access/credentials
    - It's recommended to have Administrator access to ensure proper permissions
    - [Documentation](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-files.html)

2. Binaries
    - [Terraform >=v0.14](https://www.terraform.io/downloads.html)
    - [Terragrunt](https://terragrunt.gruntwork.io/docs/getting-started/install/)

3. Hosted Zone in AWS Route53 via 2 methods
    - Have a domain registered in AWS
        - [Register a new domain](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/domain-register.html)
        - [Transfer domain registration to Route53](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/domain-transfer-to-route-53.html)
    - [Configure Route53 as your DNS service](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/migrate-dns-domain-in-use.html)

4. Terraform State and Lock files requires pre-created resources [Documentation](https://www.terraform.io/docs/language/settings/backends/s3.html)
    - S3 Bucket for storing state file
    - DynamoDB Table for storing lock files (recommended default: terraform-locks)
    - see examples folder for how to properly set

5. Database Credentials for RDS Database, create file in
`REPO_ROOT/incubator/rds.hcl`
```
locals {
  db_username="postgres"
  db_password="super-secret-password"
}
```

#### Users
- [AWS IAM spreadsheet](https://docs.google.com/spreadsheets/d/1m9n-KdT2NqIShYFnPlgmIv8Wjh0L5sGFsm4se3hYBEw/)
#### Incubator Hosting
- Documentation can be found in the incubator repository [installation-instructions/documentation](https://github.com/hackforla/incubator/tree/installation-instructions/documentation) directory 
  - Topics
    * Adding-Project.md
    * Deploying-With-Incubator.md
    * Getting-Started.md
    * Installation-Instructions.md
    * Known_Common_Errors.md
    * Setting-Up-Incubator-Environment.md