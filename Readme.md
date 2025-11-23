We’ll provision:

    VPC with public + private subnets across 2 AZs
    Internet Gateway, Route Tables
    Pub-2/Pvt-1 - Security groups
    Target groups
    AppLB in public subnets
    Launch Templates
    user_data
    Auto Scaling Group (ASG) of EC2 web servers in private subnets

    RDS (MySQL) in private subnets

    S3 bucket for static content

    Route53 record for AppLB


    Terraformproject-ha-webapp/
├── main.tf
├── variables.tf
├── outputs.tf
├── vpc.tf
├── alb.tf
├── asg.tf
├── rds.tf
├── s3.tf
├── route53.tf
├── terraform.tfvars
project structure