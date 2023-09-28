# Configuration Guide

This guide provides instructions for configuring various variables in the project to suit your specific environment.

## Packer Configuration

### All VMs

In packer/linuxTemplate.pkr.hcl and packer/windowsTemplate.pkr.hcl, modify the following variables:

* vCenter details
  * vcenter_server: Set it to the IP address of your vCenter server
  * username: Specify the username of your vCenter server
  * password: Provide the password for your vCenter server

* ESXi details
  * host: Define the ESXi host where the target VM will be created
  * datastore: Set the datastore where VMs will be built
  * network: Define the ESXi network as seen in ESXi under networking
  * http_ip: Specify the IP address of the VM control node (only for packer/linuxTemplate)

### Network/IP Configuration of Provisioned VMs

Modify network/IP configurations in the following files:

* For Ubuntu
  * d-i netcfg in packer/http/UL-preseed.cfg

* For Rocky
  * boot_command in packer/flavours/RL-pkrvars.hcl

* For Kali
  * boot_command in packer/flavours/KL-pkrvars.hcl

* For Windows 10
  * Find and replace "packer" in packer/http/win-10-setup/setup.ps1

* For Windows Server 22
  * Find and replace "packer" in packer/http/ser-22-setup/setup.ps1

* For Windows Server 16
  * Find and replace "packer" in packer/http/ser-16-setup/setup.ps1

### User Accounts

Modify user account configurations in the following files:

* For Ubuntu
  * d-i passwd in packer/http/UL-preseed.cfg
  * ssh_username and ssh_password in packer/flavours/UL-pkrvars.hcl

* For Rocky
  * user in packer/http/RL-ks.cfg
  * ssh_username and ssh_password in packer/flavours/RL-pkrvars.hcl

* For Kali
  * d-i passwd in packer/http/KL-preseed.cfg
  * ssh_username and ssh_password in packer/flavours/KL-pkrvars.hcl

* For Windows 10
  * Find and replace "packer" in packer/http/win-10-setup/Autounattend.xml

* For Windows Server 22
  * Find and replace "packer" in packer/http/ser-22-setup/Autounattend.xml

* For Windows Server 16
  * Find and replace "packer" in packer/http/ser-16-setup/Autounattend.xml

### SSH
Copy the contents of ~/.ssh/id_rsa.pub and replace the relevant SSH key in the build section of packer/linuxTemplate.pkr.hcl.

    cat ~/.ssh/id_rsa.pub

## Terraform Configuration

In terraform/main.tf, update the following variables:

* vCenter details
  * vsphere_server: Set it to the IP address of your vCenter server.
  * user: Specify the vCenter username.
  * password: Provide the vCenter password.

* ESXi details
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
