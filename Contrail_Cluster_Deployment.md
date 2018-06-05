Step1: Add Physical Servers 

You can use Bulk Import ( csv) file . Sample csv file for physical servers is 
```
Workload Type,HostName,Management IP,Disk Partition,Network Interface,MAC address,IPMI Driver,IPMI Address,IPMI UserName,IPMI Password,Memory mb,CPU's,CPU Arch,Local gb,Capabilities,Number of Network Interfaces,Interface Name,Interface MAC Address,Interface IP,Enable PXE,Interface Name,Interface MAC Address,Interface IP,Enable PXE

physical,5c10s9,10.87.74.69,,enp4s0f0,,,,,,,,,,,2,enp4s0f0,,10.87.74.69,,ens2f0,,10.1.0.2,

physical,5c10s7-node1,10.87.74.65,,eno1,,,,,,,,,,,2,eno1,,10.87.74.65,,ens2f1,,10.1.0.3,

physical,5c10s7-node3,10.87.74.67,,eno1,,,,,,,,,,,2,eno1,,10.87.74.67,,ens2f1,,10.1.0.67,

physical,5c10s11,10.87.74.70,,eno1,,,,,,,,,,,2,eno1,,10.87.74.70,,ens1f1,,10.1.0.130,

physical,5c10s12,10.87.74.71,,eno1,,,,,,,,,,,2,eno1,,10.87.74.71,,ens1f0,,10.1.0.66,
```


Step2: Create Cluster 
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

Step 4: Select the orchestration node; check the advanced option 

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

Step 7:  Verify the Summary of your cluster configuration and click provision . 