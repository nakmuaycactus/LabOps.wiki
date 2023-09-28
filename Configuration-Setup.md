# Configuration Guide

This guide provides instructions for configuring various variables in the project to suit your specific environment

## Packer Configuration

### ESXi / vCenter details

In packer/linuxTemplate.pkr.hcl and packer/windowsTemplate.pkr.hcl, modify the following variables:

* For vCenter
  * vcenter_server: Set it to the IP address of your vCenter server
  * username: Specify the username of your vCenter server
  * password: Provide the password for your vCenter server

* For ESXi
  * host: Define the ESXi host where the target VM will be created
  * datastore: Set the datastore where VMs will be built
  * network: Define the ESXi network as seen in ESXi under networking
  * http_ip: Specify the IP address of the VM control node (only for packer/linuxTemplate)

#### SSH
Copy the contents of ~/.ssh/id_rsa.pub and replace the relevant SSH key in the build section of packer/linuxTemplate.pkr.hcl

    cat ~/.ssh/id_rsa.pub

### Individual VMs

* For Ubuntu
  * Modify network/IP configurations:
    * d-i netcfg in packer/http/UL-preseed.cfg
  * Modify user account configurations:
    * d-i passwd in packer/http/UL-preseed.cfg
    * ssh_username and ssh_password in packer/flavours/UL-pkrvars.hcl
* For Rocky
  * Modify network/IP configurations:
    * boot_command in packer/flavours/RL-pkrvars.hcl
  * Modify user account configurations:
    * user in packer/http/RL-ks.cfg
    * ssh_username and ssh_password in packer/flavours/RL-pkrvars.hcl
* For Kali
  * Modify network/IP configurations:
    * boot_command in packer/flavours/KL-pkrvars.hcl
  * Modify user account configurations:
    * d-i passwd in packer/http/KL-preseed.cfg
    * ssh_username and ssh_password in packer/flavours/KL-pkrvars.hcl
* For Windows 10
  * Modify network/IP configurations:
    * Find and replace "packer" in packer/http/win-10-setup/setup.ps1
  * Modify user account configurations:
    * Find and replace "packer" in packer/http/win-10-setup/Autounattend.xml
* For Windows Server 22
  * Modify network/IP configurations:
    * Find and replace "packer" in packer/http/ser-22-setup/setup.ps1
  * Modify user account configurations:
    * Find and replace "packer" in packer/http/ser-22-setup/Autounattend.xml
* For Windows Server 16
  * Modify network/IP configurations:
    * Find and replace "packer" in packer/http/ser-16-setup/setup.ps1
  * Modify user account configurations:
    * Find and replace "packer" in packer/http/ser-16-setup/Autounattend.xml

## Terraform Configuration

In terraform/main.tf, update the following variables:

* vCenter details
  * vsphere_server: Set it to the IP address of your vCenter server
  * user: Specify the vCenter username
  * password: Provide the vCenter password

* ESXi details
  * Datacenter (ESXi datacenter)
  * packer-testing (ESXi datastore)
  * Resources (ESXi resource-pool)
  * 192.168.3.150 (ESXi IP)
  * VM Network (ESXi network)

## Ansible Configuration

Update ansible files to match updates to packer VM user accounts and configurations

* Update IP addresses in provision.sh
* In ansible/hosts file, update ansible_ssh_host, ansible_user=packer, ansible_ssh_pass=packer and ansible_password
* In ansible/esxi.yml, update the hostname, username, and password to match your ESXi details
* In ansible/rocky.yml and ansible/ubuntu.yml, update ansible_become_password
* In ansible/components/apache and ansible/components/automation.yml, update usernames
* In ansible/components/gateway.yml, update IP address
