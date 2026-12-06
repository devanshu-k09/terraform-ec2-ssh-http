# Task 4: Terraform EC2 Instance with SSH & HTTP Security Group

## Overview
This Terraform project provisions an AWS EC2 instance (Ubuntu 22.04 LTS) in `ap-south-1` with a Security Group allowing inbound SSH (port 22) and HTTP (port 80) traffic, and automatically installs Nginx via `user_data`.

## Resources Created
- **AWS Security Group (`aws_security_group`)**: Allows inbound TCP on ports 22 (SSH) and 80 (HTTP), and all outbound traffic.
- **AWS EC2 Instance (`aws_instance`)**: `t2.micro` Ubuntu 22.04 instance with Nginx installed.

## Usage
1. Configure AWS CLI: `aws configure`
2. Initialize Terraform: `terraform init`
3. Preview changes: `terraform plan`
4. Apply configuration: `terraform apply`

## Verification
- **HTTP (Port 80):** Verified via `curl http://<ec2_public_ip>` and browser.
- **SSH (Port 22):** Verified via `ssh -i task4-key.pem ubuntu@<ec2_public_ip>`.

## Cleanup
Run `terraform destroy` to remove all created AWS resources.
