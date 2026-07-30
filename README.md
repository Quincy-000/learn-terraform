# Terraform VPC + EC2 Lab

A small hands-on lab: provisioning an EC2 instance inside a custom VPC using the
official `terraform-aws-modules/vpc/aws` module, instead of relying on the AWS
account's default VPC.

## What it provisions

- A VPC (`10.0.0.0/16`) via the public `terraform-aws-modules/vpc/aws` module,
  with public and private subnets, route tables, and an internet gateway
- An Ubuntu 24.04 EC2 instance (`t3.micro`) placed in the VPC's private subnet,
  using the module's default security group

## Two real mistakes hit along the way

**1. Nested module block**
The `module "vpc"` block was accidentally declared *inside* the
`resource "aws_instance"` block. `terraform validate` failed with
`Reference to undeclared module`, since module calls must be top-level
declarations, not nested inside a resource. Fix: moved `module "vpc"` out to
its own top-level block.

**2. AZ / region mismatch**
The module's `azs` list was set to `us-east-2a/b/c` while the provider was
configured for `us-east-1`. `terraform apply` failed with
`InvalidParameterValue: availabilityZone`, since AWS won't create subnets in
AZs outside the region you're authenticated against. Fix: matched `azs` to
the provider's region (`us-east-1a/b/c`).

Because `subnet_id` is an immutable EC2 attribute, adding the VPC module's
subnet reference after the fact forced Terraform to destroy and recreate the
instance — a good first look at how `# forces replacement` shows up in a plan.

## Files

- `main.tf` — VPC module call, AMI data source, EC2 instance
- `variables.tf` — input variables
- `outputs.tf` — instance hostname output
- `terraform.tf` — provider/version configuration

## Notes

Torn down with `terraform destroy` after the exercise — this repo holds the
config, not live infrastructure.