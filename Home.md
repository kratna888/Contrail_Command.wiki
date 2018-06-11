Welcome to the Contrail_Command wiki!

Pre-Requisites - x86 server with Centos 7.4 as the base OS.

![Demo Topology](https://github.com/kratna888/OVS_Contrail/blob/master/5c10-Glacier_Latest1.pdf)

https://github.com/kratna888/OVS_Contrail/blob/master/5c10-Glacier_Latest1.pdf 


Step 0 :  kernel upgrade 

```
wget http://mirror.centos.org/centos/7/updates/x86_64/Packages/kernel-3.10.0-862.3.2.el7.x86_64.rpm
```

``` 
yum install kernel-3.10.0-862.3.2.el7.x86_64.rpm
```

Step1: SCP the contrail-command image from gdrive to your server - use build contrail-command-060218.tar

```
https://drive.google.com/drive/folders/1zy27d-pxgO9M2NyWQ2Gbrz7zVSbQlfIO
```

Step 2: On your Server install the below mentioned packages - peel, python-pip, git, ansible, 

```
yum -y install epel-release git ansible python-pip
```

Step 3: 

```
git clone https://github.com/Juniper/contrail-command-deployer.git
```

Step 4: Goto the directory contrail-command-deployer and update the contrail-command image location 

```
cd contrail-command-deployer
```

Step 5: Run the Playbook to deploy the contrail-command server 

```
ansible-playbook playbooks/deploy.yml
```