# Configuration Guide

This guide provides instructions for configuring various variables in the project to suit your specific environment. Proper configuration is essential for a smooth deployment using the autoAD project.

## Packer Configuration

### Template

In packer/linuxTemplate.pkr.hcl and packer/windowsTemplate.pkr.hcl, you need to modify the following variables:

* vcenter_server: Set it to the IP address of your vCenter server.
* host: Define the ESXi host where the target VM will be created.
* username: Specify the username of your vCenter server.
* password: Provide the password for your vCenter server.
* datastore: Set the datastore where VMs will be built.
* network: Define the ESXi network as seen in ESXi under networking.
* http_ip: Specify the IP address of the VM control node (only for packer/linuxTemplate).

### Network/IP Configuration of Provisioned VMs

For network/IP configuration of provisioned VMs, make changes in the following files:

* d-i netcfg in packer/http/UL-preseed.cfg.
* boot_command in packer/flavours/KL-pkrvars.hcl and packer/flavours/RL-pkrvars.hcl.
* Near the top of packer/http/--setup/setup.ps1 for Windows 10, Server 22, and Server 16.

### User Accounts

Modify user account configurations in the following files:

* d-i passwd in packer/http/UL-preseed.cfg and packer/http/KL-preseed.cfg.
* user in packer/http/RL-preseed.cfg.
* Find and replace "packer" in packer/http/--setup/Autounattend.xml for Windows 10, Server 22, and Server 16.

## Terraform Configuration

In terraform/main.tf, update the following variables:

* vsphere_server: Set it to the IP address of your vCenter server.
* user: Specify the vCenter username.
* password: Provide the vCenter password.
* Datacenter (ESXi datacenter)
* packer-testing (ESXi datastore)
* Resources (ESXi resource-pool)
* 192.168.3.150 (ESXi IP)
* VM Network (ESXi network)

## Ansible Configuration

* In hosts, set ansible_ssh_host, ansible_user=packer, ansible_ssh_pass=packer, and ansible_password.
* In ansible/esxi.yml, change the hostname, username, and password to match your ESXi details.
* In ansible/rocky.yml and ansible/ubuntu.yml, update ansible_become_password.
* Look for references to packer usernames/passwords in ansible/components/apache and ansible/components/automation.yml.
* Configure Rocky Linux network settings in ansible/components/gateway.yml.

## SSH
Ensure that SSH is set up. If not, use ssh-keygen to generate an SSH key, then copy the contents of ~/.ssh/id_rsa.pub and replace the relevant SSH key in the build section of packer/linuxTemplate.pkr.hcl.

## Firewall
The firewall may need to be configured or temporarily disabled for Packer to work

An example for firewalld (the default firewall on Rocky Linux)

    sudo systemctl stop firewalld