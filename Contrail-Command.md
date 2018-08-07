# Welcome to the Contrail Command install wiki!

Resource : A VM or Physical Server with 8 vCPU, 64G RAM, 300G disk.  The root directory should have minimum of 256G disk space. 

Pre-Requisites

We recommend installing Contrail Command in an x86 server with Centos 7.5 as the baseOS. 



Deployment Steps : 


Step 1: On your Server install the below mentioned packages - epel, python-pip, git, ansible.  python-pip MUST be installed after epee-release is installed when using CentOS7.

```
yum -y install epel-release git ansible
yum -y install python-pip
```

```
yum -y install git ansible-2.4.2.0
```

Step 2: git clone the contrail-command-deployer

```
git clone https://github.com/Juniper/contrail-command-deployer.git
```

Step 3: Goto the directory contrail-command-deployer and update the version that is needed in the file config/command_server.yml

```
cd contrail-command-deployer
```

Step 4: Run the Playbook to deploy the contrail-command server 

```
ansible-playbook playbooks/deploy.yml
```

step 5: Log into Contrail-Command 

https:// < IP > : 9091 

default login: admin
password: contrail123

![](https://github.com/kratna888/OVS_Contrail/blob/master/Contrail-Command.png)



****************************************************************************