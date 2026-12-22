# Terraform Production Infrastructure on AWS

## Project Overview

This project demonstrates how to provision and manage AWS infrastructure using **Terraform Infrastructure as Code (IaC)**.

The infrastructure is designed using reusable Terraform modules to create a production-style AWS environment with VPC, Public Subnets, Internet Gateway, Route Tables, Security Groups, Application Load Balancer (ALB), and Auto Scaling Group (ASG).

The main objective is to automate AWS infrastructure provisioning, improve resource management, and build scalable and reusable cloud infrastructure.

## Architecture

```text
                    Internet
                       |
                Internet Gateway
                       |
                    AWS VPC
                       |
                Public Subnets
                       |
            Application Load Balancer
                       |
                  Target Group
                       |
               Auto Scaling Group
                       |
                  EC2 Instances
```

## AWS Services Used

| AWS Service               | Purpose                                         |
| ------------------------- | ----------------------------------------------- |
| Amazon VPC                | Creates an isolated virtual network             |
| Public Subnets            | Provides network placement for public resources |
| Internet Gateway          | Enables internet connectivity                   |
| Route Table               | Manages network traffic routing                 |
| Security Groups           | Controls inbound and outbound traffic           |
| Application Load Balancer | Distributes incoming application traffic        |
| Target Group              | Routes traffic to registered EC2 instances      |
| Auto Scaling Group        | Manages EC2 instance capacity                   |
| Amazon EC2                | Provides virtual server instances               |

## Tools and Technologies

- Amazon Web Services (AWS)
- Terraform
- Linux (Ubuntu)
- AWS CLI
- HCL
- Git
- GitHub

## Project Structure

```text
terraform-production/
│
├── main.tf
├── variables.tf
├── outputs.tf
│
└── modules/
    │
    ├── alb/
    │   ├── main.tf
    │   ├── outputs.tf
    │   └── variables.tf
    │
    ├── asg/
    │   ├── main.tf
    │   └── variables.tf
    │
    ├── security/
    │   ├── main.tf
    │   ├── outputs.tf
    │   └── variables.tf
    │
    └── vpc/
        ├── main.tf
        ├── outputs.tf
        └── variables.tf
```

## Implementation Steps

### Step 1: Configure AWS CLI

Configure AWS credentials to allow Terraform to communicate with AWS.

```bash
aws configure
```

### Step 2: Initialize Terraform

```bash
terraform init
```

Initializes the Terraform working directory and downloads the required AWS provider.

### Step 3: Format Terraform Files

```bash
terraform fmt -recursive
```

Formats all Terraform configuration files.

### Step 4: Validate Configuration

```bash
terraform validate
```

Checks the Terraform configuration for syntax and configuration errors.

### Step 5: Review Infrastructure Plan

```bash
terraform plan
```

Displays the AWS resources Terraform intends to create, update, or destroy.

### Step 6: Provision AWS Infrastructure

```bash
terraform apply
```

Creates the planned AWS infrastructure after reviewing and approving the changes.

### Step 7: Verify Infrastructure

Verify the created resources through the AWS Management Console.

Check:

- VPC and Subnets
- Internet Gateway and Route Tables
- Security Groups
- Application Load Balancer
- Target Group
- Auto Scaling Group
- EC2 Instances

### Step 8: Destroy Infrastructure

```bash
terraform destroy
```

Destroys Terraform-managed infrastructure when the project is no longer required.

## Key Features

- Infrastructure as Code using Terraform.
- Modular and reusable Terraform configuration.
- Automated AWS infrastructure provisioning.
- VPC and public subnet configuration.
- Internet Gateway and route table configuration.
- Security Group management.
- Application Load Balancer configuration.
- Auto Scaling Group configuration.
- Centralized variable management.
- Terraform formatting and validation.

## Learning Outcomes

Through this project, I gained practical experience in:

- Understanding Infrastructure as Code (IaC).
- Creating AWS infrastructure using Terraform.
- Working with Terraform modules.
- Configuring VPC, subnets and networking.
- Connecting resources using module inputs and outputs.
- Configuring Application Load Balancers.
- Understanding Auto Scaling Groups.
- Managing AWS infrastructure through Terraform commands.
- Organizing infrastructure code for reusability.

## Security and Best Practices

- Never upload AWS access keys or secret credentials to GitHub.
- Use IAM users or roles with appropriate permissions.
- Avoid exposing unnecessary ports in Security Groups.
- Review Terraform plans before applying changes.
- Use a remote backend with state locking for collaborative environments.
- Add sensitive files such as `terraform.tfstate`, `.terraform/` and `*.tfvars` containing secrets to `.gitignore`.
- Review AWS resource costs before deployment.

## Project Status

**Project:** Terraform Production Infrastructure on AWS

**Category:** Cloud Computing / DevOps

**Status:** Learning and Implementation

## Author

**Monika M**

- GitHub Profile: [monika-M14](https://github.com/monika-M14)
- Project Repository: [https://github.com/monika-M14/terraform_production.git](https://github.com/monika-M14/terraform_production.git)

**Technologies:** AWS | Terraform | Linux | DevOps | Infrastructure as Code

---

*This project is developed for hands-on learning and practical experience with AWS infrastructure automation using Terraform.*

