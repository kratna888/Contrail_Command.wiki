#Welcome to Contrail Cloud Deployment Guide !

Below is a list of prerequisites that needs to be taken care of prior to the deployment 

Step a) Compute node kernel version should be - kernel-3.10.0-862.3.2.el7.x86_64; Else kernel upgrade is required. Below are the steps to upgrade the kernel. 

Step a1) Download the rpm package 
```
wget http://mirror.centos.org/centos/7/updates/x86_64/Packages/kernel-3.10.0-862.3.2.el7.x86_64.rpm
```

Step a2) Install kernel 
``` 
yum install kernel-3.10.0-862.3.2.el7.x86_64.rpm
```

Step a3) reboot the node 

Reboot the compute node 

Step a4) Verify kernel version 

```
uname -r
```

step a+ : Resource Request

Contrail Controller - 8 vcpu , 64G memory , 300 G storage 
Openstack Controller - 4 vCPU , 32G Memory , 100G Storage 
CSN :  4 vCPU , 16G Memory , 100G Storage 
Compute nodes  - depends on the workloads 

Step b: Ping Test. 

There are various roles in a Cluster Deployment:
 
a) Contrail-Controller Node

b) OpenStack Node

c) Contrail Services Node

d) Compute Node

All Servers used in the cluster (as Contrail-Controller Node, Openstack Node, Compute Node, CSN Node) should be able to ping each other via mgmt interface as well as data interface. 

For instance: 

1. Ping from Contrail-Controller to OpenStack Node via mgmt & data interface. These two ping should succeed. Likewise, Ping from Contrail-Controller to Compute, CSN Nodes via mgmt & data interface should succeed. 

2. Ping from OpenStack Node to Compute Node and CSN Node via mgmt and data interface should succeed. 

3. Ping from Compute Node to CSN node via mgmt and data interface should succeed. 


In addition, Contrail-Command server should be able to ping all the nodes in the cluster ( Contrail-Controller, OpenStack Node, Compute Node, CSN Node ) via mgmt interfaces. 


Step C: NTP should be running on all servers and it should be synced .

```
ntpstat

synchronised to NTP server (10.84.5.100) at stratum 3 
   time correct to within 106 ms
   polling server every 128 s
```


Cluster Deployment Steps 
========================

Sample Cluster Topology 

![](https://github.com/kratna888/OVS_Contrail/blob/master/Screen%20Shot%202018-06-12%20at%209.31.11%20PM.png)

Step1: Add Physical Servers 

![](https://github.com/kratna888/OVS_Contrail/blob/master/Add_Servers.png)

Use Bulk Import option for large deployments - Bulk Import option takes a csv file input. Sample csv file for physical servers is provided below. You must have the "header" line as the first line in the csv file.  You need to change the IP address and interface names to match each Contrail cluster node's setting.

NOTE: the demo topology above only has 1 Compute node, 5c10s12. If you are deploying additional Compute nodes, you need to include them in the csv file.

```
Workload Type,HostName,Management IP,Disk Partition,Network Interface,MAC address,IPMI Driver,IPMI Address,IPMI UserName,IPMI Password,Memory mb,CPU's,CPU Arch,Local gb,Capabilities,Number of Network Interfaces,Interface Name,Interface MAC Address,Interface IP,Enable PXE,Interface Name,Interface MAC Address,Interface IP,Enable PXE

physical,5c10s9,10.87.74.69,,enp4s0f0,,,,,,,,,,,2,enp4s0f0,,10.87.74.69,,ens2f0,,10.1.0.2,

physical,5c10s7-node1,10.87.74.65,,eno1,,,,,,,,,,,2,eno1,,10.87.74.65,,ens2f1,,10.1.0.3,

physical,5c10s7-node3,10.87.74.67,,eno1,,,,,,,,,,,2,eno1,,10.87.74.67,,ens2f1,,10.1.0.67,

physical,5c10s12,10.87.74.71,,eno1,,,,,,,,,,,2,eno1,,10.87.74.71,,ens1f0,,10.1.0.66,
```

Step2: Create Cluster 

![](https://github.com/kratna888/OVS_Contrail/blob/master/Create_Cluster.png)

```
Container Register = 10.84.5.81:5000
insecure = check this box 
Contrail Version = ocata-5.0-82

Default vRouter Gateway = leave this empty 

Encap Priority = VXLAN, MPLSoUDP, MPLSoGRE
```

 Check Advanced Options

```
CONTROL_NODES = This is the data interface of the contrail-controller
```

Step 3: Select the contrail-control node 

![](https://github.com/kratna888/OVS_Contrail/blob/master/Select_Controller_Node.png)

Step 4: Select the orchestration node; check the advanced option 

![](https://github.com/kratna888/OVS_Contrail/blob/master/Orchestration.png)
```
Control & Data network internal VIP = Management Network Virtual IP address  <--- this is your internal VIP = external 
```

Please note currently due to a bug ,you cannot specify different VIPs for internal and external. In addition, this VIP IP must be routable so in my case, I had chosen an IP from mgmt network. 

Kolla Globals : If you have non HA setup ,

``` 
enable_haproxy    yes
```

If you have HA setup , this value will be automatically set to yes. 

select the openstack node 

Step 5: Select the Compute Nodes

Step 6: Select the Contrail Service Node 

![](https://github.com/kratna888/OVS_Contrail/blob/master/CSN.png)


Step 7:  Verify the Summary of your cluster configuration and click provision . 


![](https://github.com/kratna888/OVS_Contrail/blob/master/Cluster_Provisioning.png)



*******************************************************************************




Workarounds:

In-case the contrail-ansible-deployer fail to provision cluster the setup wizard will remain in provisioning stage waiting for the provisioning_state to change. In order to proceed further, after successful cluster provision, user has to manually send a curl request to set the provisioning_state to CREATED.
Sample curl request below. Please update cluster resource UUID and x-auth-token to yours

How to find the Cluster UUID ?

```
[root@demo-server]# pwd
/var/tmp/contrail_cluster
[root@demo-server]# ls
23b27a45-c61c-46e3-aa61-858c56929c39  config
[root@demo-server]#
UUID = 23b27a45-c61c-46e3-aa61-858c56929c39
```

```
curl --insecure -X PUT \
  https://<command-container-ip>:9091/contrail-cluster/43f4388a-4d86-49fe-af0c-59e3c1bca451 \
  -H 'Content-Type: application/json' \
  -H 'x-auth-token: 3191f984-9738-49d8-ab78-3dc89c4b8209' \
  -d '{
    "contrail-cluster": {
        "provisioning_state": "CREATED",
        "uuid": "43f4388a-4d86-49fe-af0c-59e3c1bca451"
    }
}'
```
To get the auth-token from the local keystone, use the following sample curl request.

```
curl -i -k \
 -H "Content-Type: application/json" \
 -d '
{ "auth": {
   "identity": {
     "methods": ["password"],
     "password": {
       "user": {
         "name": "admin",
         "domain": { "id": "default" },
         "password": "contrail123"
       }
     }
   },
   "scope": {
     "project": {
       "name": "admin",
       "domain": { "id": "default" }
     }
   }
 }
}' \
 "https://localhost:9091/keystone/v3/auth/tokens" ; echo
```

If you cannot log into UI, delete the keystone endpoint from sql database 

Logging into sql 

Step 1 : log into the contrail_mysql docker 

Step 2: log into the sql database 

```
root@demo-server-11:/# mysql -uroot -pcontrail123
```

```
use contrail_test;

select * from contrail_cluster;

select * from endpoint;
```

```
delete from endpoint where name='keystone';
```

Above command will delete keystone endpoint, which will let the user login to UI using local keystone.

Then edit all other endpoints via ui (infrastructure/cluster Advanced Options -> Endpoints) .

Finally add the keystone endpoint as well via UI


### Log into Contrail-Command UI 

### infrastructure/cluster Advanced Options -> Endpoints


User will need to create endpoints if contrail-command did not provision cluster.
add following endpoint from infrastructure/cluster Advanced Options -> Endpoints

![](https://github.com/kratna888/OVS_Contrail/blob/master/endPoints.png) 

In the above endpoints section :

VIP IP = 10.87.74.110

CONTRAIL-CONTROLLER IP = 10.87.74.69 

name: keystone Public URL: http://10.87.74.110:5000  <-- VIP IP

name: compute Public URL: http://10.87.74.110:8774    <-- VIP IP

name: baremetal Public URL: http://10.87.74.110:6385  <-- VIP IP 

name: glance Public URL: http://10.87.74.110:9292     <-- VIP IP 

name: swift Public URL: http://10.87.74.110:8080      <-- VIP IP 

name: config Public URL: http://10.87.74.69:8082   <-- Contrail-Controller IP

name: telemetry Public URL: http://10.87.74.69:8081  <-- Contrail-Controller IP

name: nodejs Public URL: https://10.87.74.69:8143   <-- Contrail-Controller IP


Workaround 2 :  For bug https://bugs.launchpad.net/juniperopenstack/+bug/1775129

restart the container - contrail_command

