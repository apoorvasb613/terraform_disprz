**Terraform Assignment**

Terraform AWS VPC + EC2 Setup

Overview
This project creates a basic AWS infrastructure using Terraform. It includes a custom VPC, public and private subnets, two EC2 instances, and a Jenkins pipeline for automation. The public EC2 runs NGINX and is accessible from the internet, while the private EC2 is not exposed.

Architecture

```
Internet
   ↓
Internet Gateway
   ↓
Public Subnet → EC2 (NGINX)
   ↓
Private Subnet → EC2
```

Project Structure

```
terraform-aws-vpc-ec2/
├── Jenkinsfile
├── terraform/
│   ├── main.tf
│   ├── providers.tf
│   ├── variables.tf
│   ├── outputs.tf
│   └── modules/
│       ├── networking/
│       ├── ssh-key/
│       └── ec2/
└── scripts/
    └── install_nginx.sh
```

Prerequisites
AWS account
AWS CLI configured
Terraform installed
Jenkins (optional)

Steps to Run

Go to terraform folder

```
cd terraform-aws-vpc-ec2/terraform
```

Initialize Terraform

```
terraform init
```

Validate configuration

```
terraform validate
```

Plan deployment

```
terraform plan
```

Apply infrastructure

```
terraform apply -auto-approve
```

Access Application

Get the public IP of the EC2 instance from AWS console and open it in a browser:

```
http://<public-ip>
```

You should see the NGINX default page.

SSH Access

```
chmod 400 terraform-key.pem
ssh -i terraform-key.pem ec2-user@<public-ip>
```

Jenkins Automation
The Jenkinsfile automates terraform init, plan, and apply. Connect your repository to Jenkins and run the pipeline.

Cleanup

```
terraform destroy -auto-approve
```

Notes
Update AMI ID based on your region
Avoid keeping port 22 open to all in real environments
Store the generated .pem file securely

Final Result
Public EC2 running NGINX and accessible from the internet
Private EC2 isolated inside the VPC
Infrastructure fully created using Terraform
