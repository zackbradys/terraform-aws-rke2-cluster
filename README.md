# Terraform Module for RKE2 on AWS

**Please review the information below and follow the instructions to deploy this module!**

## Prerequisites

- Git Utility, Terminal Utility, and Terraform `~> 1.0` with Access to the AWS Provider Plugin (`~> 6.0`)
- AWS Commercial or AWS GovCloud Account with the appropriate elevated privileges to interact with AWS Services
- An existing public AWS Route53 hosted zone for the `domain` variable in the same AWS account
  - The module looks up the provided and existing hosted zone and creates `A` records at the zone apex (`example.com`) and wildcard (`*.example.com`), so neither record can already exist in Route53
- An available AMI for the `ami_id` variable, such as Amazon Linux 2023 or Rocky Linux (the code uses `yum`)

## What Gets Deployed

With the default variables, the module creates the following in a new VPC (`10.0.0.0/16`), with the following resources...

- 1 bastion host (`c5.large`) in a public subnet with no network restrictions on the security group
- 3 control plane nodes (`m5.2xlarge`) and 3 worker nodes (`m5.2xlarge`) in private subnets across 3 availability zones
- 1 NAT gateway, 2 classic ELBs (control plane and ingress), IAM instance profiles, and Route53 records

Review the costs of these resources before deploying. Instance types and counts can be changed with the optional variables in `variables.tf`.

## Configuration

**Step 1:** Ensure Terraform is installed and create a working directory.

**Step 2:** Copy the code below into a file named `main.tf` and set the required variables or additional optional variables!

```bash
module "rke2-cluster" {
  source  = "zackbradys/rke2-cluster/aws"
  version = "1.4.1"

  region        = "us-east-1"
  access_key    = "ACCESS_KEY_HERE"
  secret_key    = "SECRET_KEY_HERE"
  key_pair_name = "AWS_KEY_PAIR_NAME"
  ami_id        = "ami-0703bfb5ad27af657"
  domain        = "DOMAIN_NAME"
  prefix        = "rke2-cluster"
  token         = "RANDOM_TOKEN_HERE"
}
```

**Step 3:** Run the commands below to deploy and provision your infrastructure!

```bash
terraform init

terraform plan

terraform apply --auto-approve
```

**Step 4:** Grab a coffee and wait about 10 minutes and access your RKE2 Cluster!! The outputs include the public IP of the bastion host (`instance_ips_bastion`) and the private IPs of the nodes (`instance_ips_control`, `instance_ips_controls`, `instance_ips_worker`).

- To use `kubectl` on a node... SSH into the bastion host, then into a control plane node, and run `kubectl` commands.
- To use `kubectl` locally... copy the kubeconfig (`/etc/rancher/rke2/rke2.yaml`) from a control plane node and change its `server` from `https://127.0.0.1:6443` to `https://<domain>:6443`.

### Contributing

Please utilize GitHubs features such as Issues, Forks, and Pull Requests to contribute to this code!
