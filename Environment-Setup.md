# Getting Started Guide

Follow these steps to set up your environment and start using the LabOps project

## Step 1: Set Up ESXi/VCenter

Before you begin, ensure that you have the necessary VMware infrastructure in your environment. Here's what you need to do:

**1.1 Create a VMware account:**

* If you don't already have one, sign up for a VMware account on the [official website.](https://customerconnect.vmware.com/home)

**1.2 Download VMware Software:**

* Download the following software from the [official VMware website:](https://customerconnect.vmware.com/evalcenter?p=vsphere-eval-8)

  * VMware vSphere Hypervisor ESXi ISO

  * VMware vCenter Server Appliance

**1.3 ESXi Installation:**

* Follow the official documentation for detailed instructions on installing and setting up ESXi: [Installing and Setting Up ESXi](https://docs.vmware.com/en/VMware-vSphere/8.0/vsphere-esxi-installation/GUID-93D0227B-E5ED-40B0-B8E2-71141A32EB00.html).

**1.4 vCenter Setup:**

* To manage your ESXi host efficiently, set up vCenter by following this guide: [VMware vSphere 8 - Installing vCenter Server 8 VCSA Appliance](https://www.youtube.com/watch?v=he2_4I5JeeA).

## Step 2: (Optional): Download ISO Files

Packer downloads and caches the ISO files in the control node itself by default, optionally you can upload the ISO files to an ESXi datastore and point Packer to the datastore instead:

* [Windows 10](https://www.microsoft.com/en-au/software-download/windows10ISO)
* [Win Server 2022](https://info.microsoft.com/ww-landing-windows-server-2022.html)
* [Win Server 2016](https://info.microsoft.com/ww-landing-windows-server-2016.html)
* [Ubuntu Linux](https://releases.ubuntu.com/16.04/ubuntu-16.04.7-server-amd64.iso)
* [Rocky Linux](https://download.rockylinux.org/pub/rocky/9/isos/x86_64/Rocky-9.2-x86_64-dvd.iso)
* [Kali Linux](https://cdimage.kali.org/kali-2023.3/kali-linux-2023.3-installer-amd64.iso)

## Step 3: Set Up a VM Control Node

You'll need a VM control node to manage your infrastructure. Here's how to create it:

**3.1 Choose the control node's Operating System:**

* Testing was done on a Rocky Linux 9.2 VM with 200GB+ of memory.

**3.2 Download the control node ISO:**

* Download the Rocky Linux 9.2 VM ISO file from the [official Rocky Linux website.](https://download.rockylinux.org/pub/rocky/9/isos/x86_64/Rocky-9.2-x86_64-dvd.iso) 

**3.3 VM Creation in ESXi:**

* In ESXi, follow these steps:
  * Upload the control node ISO file to a datastore.
  * Click "Create/Register VM."
  * Configure the VM with the following specifications:
    * Guest OS Family and Version: Linux and Red Hat Enterprise Linux 9 64-bit (Rocky OS specific Linux version)
    * Hard Disk 1: 200GB+
    * CD/DVD Drive 1: Datastore ISO file
    * CD/DVD Media: [datastore] path/to/iso/file
  * Navigate to the VM and power it on.
  * In the VM, go through all the installation setup and assign a static IP

## Step 4: VM Configuration

**4.1 Clone the Repository:**

Clone the LabOps repository from inside your VM control node:

    git clone https://github.com/nakmuaycactus/LabOps.git

**4.2 Install Required Dependencies:**

To work with the LapOps project, you need to install specific dependencies on your local system:

* Official docs for installing Packer, Terraform, and Ansible:

  * [Packer](https://developer.hashicorp.com/packer/tutorials/docker-get-started/get-started-install-cli)
  * [Terraform](https://developer.hashicorp.com/terraform/tutorials/aws-get-started/install-cli)
  * [Ansible](https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html)

Specifically for Rocky Linux 9.2, execute the following commands:

    sudo yum install -y yum-utils
    sudo yum-config-manager --add-repo https://rpm.releases.hashicorp.com/RHEL/hashicorp.repo
    sudo yum -y install packer
    sudo yum -y install terraform
    sudo dnf install epel-release
    sudo dnf install ansible

**4.3 SSH:**
Generating a SSH key is required to talk to VMs to be provisioned and customised

If SSH is not setup, use ssh-keygen to generate an SSH key

    ssh-keygen

**4.4 Firewall:**
The firewall may need to be configured or temporarily disabled for Packer to work

An example for firewalld (the default firewall on Rocky Linux)

    sudo systemctl stop firewalld

## Step 5: Project configuration changes

Continue to the [configuration setup wiki page](https://github.com/nakmuaycactus/LabOps/wiki/Configuration-Setup) for a detailed overview of modifying required configurations to get the project to work in your specific environment
