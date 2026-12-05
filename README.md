# terraform-aws-ec2
This is our first module 


cat <<'EOF' > main.tf
module "ec2" {
  source  = "murustemov/ec2/aws"
  }
EOF


# Terraform AWS EC2 Module

A reusable Terraform module for deploying Amazon EC2 instances on AWS.

## Terraform Registry

https://registry.terraform.io/modules/farrukh90/ec2/aws/latest

## Prerequisites

Before using this module, make sure you have:

- An AWS account
- Terraform installed
- AWS CLI installed
- AWS credentials configured
- Required IAM permissions to create EC2 resources

## Quick Start

### Step 1: Configure AWS credentials

```bash
aws configure
```

Verify your AWS connection:

```bash
aws sts get-caller-identity
```

### Step 2: Create a project directory

```bash
mkdir terraform-ec2
cd terraform-ec2
```

### Step 3: Create main.tf

Run the following command:

```bash
cat <<'EOF' > main.tf
provider "aws" {
  region = "us-east-1"
}

module "ec2" {
  source  = "farrukh90/ec2/aws"
  version = "0.0.1"
}
EOF
```

### Step 4: Initialize Terraform

Download the required providers and modules.

```bash
terraform init
```

### Step 5: Validate the configuration

```bash
terraform validate
```

### Step 6: Preview the infrastructure

```bash
terraform plan
```

Review the resources that Terraform will create.

### Step 7: Deploy the infrastructure

```bash
terraform apply
```

Enter `yes` when prompted to confirm the deployment.

### Step 8: Verify the deployment

1. Log in to the AWS Management Console.
2. Navigate to EC2.
3. Select Instances.
4. Verify that your instance is running.

## Inputs

For available configuration options, visit:

https://registry.terraform.io/modules/farrukh90/ec2/aws/latest?tab=inputs

## Outputs

Display the available Terraform outputs:

```bash
terraform output
```

For module-specific outputs, visit:

https://registry.terraform.io/modules/farrukh90/ec2/aws/latest?tab=outputs

## Clean Up

To delete the infrastructure created by Terraform:

```bash
terraform destroy
```

Enter `yes` when prompted.

## Troubleshooting

If you encounter an issue, verify:

- AWS credentials are configured correctly.
- Your IAM user or role has sufficient permissions.
- The selected AWS region is correct.
- All required module inputs are provided.
- Terraform initialization completed successfully.

## Cost

Deploying AWS resources may incur charges.

Remember to destroy unused resources to avoid unnecessary costs.

## Author

Mirlan Urustemov

## Contributions

Contributions, suggestions, and improvements are welcome.