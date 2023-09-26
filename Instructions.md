## Instructions

ssh is required, use `ssh-keygen` if ssh has not been setup

then `cat ~/.ssh/id_rsa.pub` and copy the big string in the middle and use it to replace the big string in the build section of packer/linuxTemplate.pkr.hcl

Build VMDK/OVF files by running Packer

    sh build.sh

Provision VMs by running Terraform/Ansible

    sh provision.sh