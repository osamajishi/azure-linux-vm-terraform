# Deploying an Azure Virtual Network and Linux Virtual Machine with Terraform

## Objective

Provision an Azure virtual network, subnet, public IP address, network security group, storage account, SSH key, and Linux virtual machine in East US using Terraform.

## Resources Created

- Virtual network `myVnet`, `10.0.0.0/16`, East US
- Subnet `mySubnet`, `10.0.1.0/24`
- Public IP address `myPublicIP`, dynamic IPv4 allocation
- Network security group `myNetworkSecurityGroup` with an inbound SSH rule on port 22
- Storage account `diageb7ae55efd12d7a1`, Standard_LRS, for boot diagnostics
- Linux virtual machine `myVM`, Standard_B2s, Ubuntu 22.04 LTS
- Terraform files `main.tf`, `variables.tf`, `output.tf`, `providers.tf`, and `ssh.tf`, plus `template.json` at the repository root

## Implementation

### 1. Upload the Terraform configuration files

Uploaded `main.tf`, `variables.tf`, `output.tf`, `providers.tf`, and `ssh.tf` to the workspace.

![Upload Terraform files](images/01-upload-terraform-files.png)

### 2. Initialize Terraform

Ran `terraform init -upgrade` to initialize the working directory and download the `azurerm`, `azapi`, `random`, and `tls` providers.

![Terraform init](images/02-terraform-init.png)

### 3. Generate the execution plan

Ran Terraform plan to preview the resources to be created, including the SSH public key resources.

![Terraform plan](images/03-terraform-plan.png)

### 4. Apply the configuration

Applied the plan to provision the virtual network, subnet, public IP address, network security group, network interface, storage account, SSH key, and Linux virtual machine.

![Terraform apply](images/04-terraform-apply.png)

### 5. Review the deployed resources

Reviewed the resource group to confirm the virtual machine, virtual network, public IP address, network security group, network interface, storage account, and SSH key were created in East US.

![Resource group resources](images/05-resource-group-resources.png)

## Validation

Ran `terraform output public_ip_address`, which returned `20.124.111.125`, confirming the deployed virtual machine public IP address.

![Verify public IP output](images/06-verify-public-ip-output.png)

## Key Learnings

- Declaring Azure infrastructure with Terraform
- Terraform init, plan, apply, and output workflow
- Virtual network and subnet addressing in Terraform
- Network security group rules for SSH access
- Generating and using SSH keys for a Linux virtual machine
