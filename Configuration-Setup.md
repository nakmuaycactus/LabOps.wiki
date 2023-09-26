A few variables in the project need to be modified to suit each specific environment.

**In packer/linuxTemplate.pkr.hcl and packer/linuxTemplate.pkr.hcl**

* variable "vcenter_server" {default="192.168.3.156"} is the IP of your vCenter server

* variable "host" {default="localhost.localdomain"} is the ESXi host where the target VM is created

* variable "username" {default="administrator@vsphere.local"} is the username of your vCenter server

* variable "password" {default="Thrunters1!FTW"} is the password of your vCenter server

* variable "datastore" {default="AD-VMs"} is the datastore where VMs are built to

* variable "network" {default="VM Network"} is the ESXi network as seen in ESXi under networking

* variable "http_ip" {default="192.168.3.157"} is the IP of the VM control node (packer/linuxTemplate only)

**For the network / IP configuration of provisioned VMs**

* d-i netcfg in packer/http/UL-preseed.cfg

* boot_command in packer/flavours/KL-pkrvars.hcl and packer/flavours/RL-pkrvars.hcl

* near the top in packer/http/*-*-setup/setup.ps1 for Windows 10, Server 22 and Server 16

**For the created user accounts**

* d-i passwd in packer/http/UL-preseed.cfg and packer/http/KL-preseed.cfg

* user in packer/http/RL-preseed.cfg

* find/replace "packer" in packer/http/*-*-setup/Autounattend.xml for Windows 10, Server 22 and Server 16

**terraform/main.tf variables**

* vsphere_server = "192.168.3.156" #vCenter server IP

* user = "administrator@vsphere.local" #vCenter username

* password = "Thrunters1!FTW" #vCenter password

* name = "Datacenter" #ESXi datacenter

* name = "packer-testing" #ESXi datastore

* name = "Resources" #ESXi resource-pool 

* name = "192.168.3.150" #ESXi IP

* name = "VM Network" # ESXi network

**ansible variables**

* in hosts: ansible_ssh_host, ansible_user=packer, ansible_ssh_pass=packer, ansible_password

* in ansible/esxi.yml change hostname, username, password to ESXi details

* in ansible/rocky.yml and ansible/ubuntu.yml: ansible_become_password

* packer username/password references in ansible/components/apache and ansible/components/automation.yml

* rocky network configuration in ansible/components/gateway.yml

ssh is required, use ssh-keygen if ssh has not been setup

then cat ~/.ssh/id_rsa.pub and copy the big string in the middle and use it to replace the big string in the build section of packer/linuxTemplate.pkr.hcl

Build VMDK/OVF files by running Packer