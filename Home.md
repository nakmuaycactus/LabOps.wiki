# Welcome to the autoAD wiki!

This project aims to deploy a combined fully functional Windows Active Directory and multi-flavoured Linux home lab with the run of a script. This project combines the use of Packer, Terraform and Ansible together with an ESXi and (somewhat optionally) vCenter setup to - firstly - create baseline images for several Windows and Linux flavours and - secondly - provision the baseline images into automated VMs.

## Features

* Packer is used to create VMDK/OVF files based on (either local or remote) iso files.
    
* Terraform is used to provision virtual machines based on Packer's exported iso files.

* Ansible is used to apply post-provisioning to Terraform's provisioned machines.

## Environment Setup

See the [enviroment setup](https://github.com/nakmuaycactus/autoAD/wiki/Environment-Setup) wiki page for a detailed overview

## Configuation Setup

See the [configuation setup](https://github.com/nakmuaycactus/autoAD/wiki/Configuation-Setup) wiki page for a detailed overview

## Instructions

ssh is required, use `ssh-keygen` if ssh has not been setup

then `cat ~/.ssh/id_rsa.pub` and copy the big string in the middle and use it to replace the big string in the build section of packer/linuxTemplate.pkr.hcl

Build VMDK/OVF files by running Packer

    sh build.sh

Provision VMs by running Terraform/Ansible

    sh provision.sh

## Featured VMs

[Rocky Linux](https://github.com/nakmuaycactus/autoAD#rocky-linux)

Configured to have Packer, Terraform, and Ansible for recursive provisioning - This VM can act as the control node for the lab.

[Ubuntu Linux](https://github.com/nakmuaycactus/autoAD#ubuntu-linux)

Includes an intentionally vulnerable web app with vulnerabilities like susceptibility to SQLi, web shell uploads and brute force attacks. The VM is additionally set up with different logging types and technology, including Auditd, Auditbeat, Falco, and Apache logging.

[Kali Linux](https://github.com/nakmuaycactus/autoAD#kali-linux)

Standard Kali install for now, perhaps sliver and caldera eventually

[Windows Server 2022](https://github.com/nakmuaycactus/autoAD#windows-server-2022)

Standard Windows Server 22 install, will be a domain controller eventually

[Windows 10](https://github.com/nakmuaycactus/autoAD#windows-10)

Standard Windows 10 desktop, will be domain joined eventually

[Windows Server 2016](https://github.com/nakmuaycactus/autoAD#windows-server-2016)

Dead broke for now...