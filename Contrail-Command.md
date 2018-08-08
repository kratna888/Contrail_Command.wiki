# Welcome to the Contrail Command install wiki!

Resource : A VM or Physical Server with 8 vCPU, 64G RAM, 300G disk.  Out of this 300G, 256G should be allocated to /root directory. Internet access is needed from this server.

Pre-Requisites

We recommend installing Contrail Command in an x86 server with Centos 7.5 as the baseOS. 



Deployment Steps : 


Step 1: On your Server install the below mentioned packages - epel, python-pip, git, ansible.  python-pip MUST be installed after epel-release is installed when using CentOS7.

```
yum -y install epel-release 
yum -y install python-pip
```

```
yum -y install git ansible-2.4.2.0
```

Step 2: git clone the contrail-command-deployer [ The containers will be posted on hub.juniper.net ] , customer needs to get the username /password 

```
git clone https://github.com/Juniper/contrail-command-deployer.git
```


Please Note:  contrail-command-deployer will be published with the General Availability version that is needed in the file config/command_server.yml



Step 3: Update the username /password in file contrail-command-deployer/config/command_server.yml; Then Goto Contrail-Contrail-Command-Deployer directory . 

default login: admin
password: contrail123

```
cd Contrail-Command-Deployer
```

Step 4: Run the Playbook deploy.yml to deploy the Contrail-Command server 

```
ansible-playbook playbooks/deploy.yml
```

step 5: Log into Contrail-Command 

https:// < IP > : 9091 

default login: admin
password: contrail123


![](https://github.com/kratna888/OVS_Contrail/blob/master/Contrail-Command.png)



****************************************************************************