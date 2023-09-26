To get started, follow these steps to set up your environment:

**1. Setup ESXi/Vcenter in your enviroment**

[Make a VMware account](https://customerconnect.vmware.com/home)

Download both the VMware vSphere Hypervisor ESXi ISO and VMware vCenter Server Appliance from the [official website](https://customerconnect.vmware.com/evalcenter?p=vsphere-eval-8)

Further details on ESXi installation - [Installing and Setting Up ESXi](https://docs.vmware.com/en/VMware-vSphere/8.0/vsphere-esxi-installation/GUID-93D0227B-E5ED-40B0-B8E2-71141A32EB00.html)

A good guide on setting up vCenter and linking to ESXi - [VMware vSphere 8 - Installing vCenter Server 8 VCSA appliance](https://www.youtube.com/watch?v=he2_4I5JeeA)

**2. Setup a VM control node**

Testing was done on a Rocky Linux 9.2 VM with 200GB+ memory

For detailed instructions: 

Download the [Rocky Linux 9.2 VM iso](https://download.rockylinux.org/pub/rocky/9/isos/x86_64/Rocky-9.2-x86_64-dvd.iso) 

In ESXi: 
* Upload the iso file to a datastore
* Click Create/Register VM
* Create a new virtual machine with the following specs
  * Guest OS family and version: Linux and Red Hat Enterprise Linux 9 64bit
  * Hard Disk 1: 200GB+
  * CD/DVD Drive 1: Datastore ISO file
  * CD/DVD Media: [datastore]path/to/iso/file
* Navigate to the VM and power on

In the VM, go through all the installation setup and assign a static IP

**3. Install the required dependencies on your local system**

* [Packer](https://developer.hashicorp.com/packer/tutorials/docker-get-started/get-started-install-cli)
* [Terraform](https://developer.hashicorp.com/terraform/tutorials/aws-get-started/install-cli)
* [Ansible](https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html)

Example for Rocky 9.2

    curl -fsSL https://apt.releases.hashicorp.com/gpg | sudo apt-key add -
    sudo apt-add-repository "deb [arch=amd64] https://apt.releases.hashicorp.com $(lsb_release -cs) main"
    sudo apt-get update && sudo apt-get install packer
    sudo yum -y install terraform
    pip3.11 install --include-deps ansible

**4. Clone this repository from inside your VM control node**

    git clone https://github.com/nakmuaycactus/autoAD.git

**5. Optionally download any necessary ISO files to store in an ESXi datastore**

* [Windows 10](https://www.microsoft.com/en-au/software-download/windows10ISO)
* [Win Server 2022](https://info.microsoft.com/ww-landing-windows-server-2022.html)
* [Win Server 2016](https://info.microsoft.com/ww-landing-windows-server-2016.html)
* [Ubuntu Linux](https://releases.ubuntu.com/16.04/ubuntu-16.04.7-server-amd64.iso)
* [Rocky Linux](https://download.rockylinux.org/pub/rocky/9/isos/x86_64/Rocky-9.2-x86_64-dvd.iso)
* [Kali Linux](https://cdimage.kali.org/kali-2023.3/kali-linux-2023.3-installer-amd64.iso)