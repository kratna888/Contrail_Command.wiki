Troubleshooting Notes
======================

Issue 0: If you cannot log into the new UI - Contrail Command - https://<ip>:9091 then,

```
iptables -F 
``` 

Issue 1:  If you encounter - UNREACHABLE issues when you are provisioning the cluster 

Step 1: Log into the Contrail Command Server 

```
ssh  root@10.105.5.187
root@10.105.5.187's password:
```

Step 2: List the dockers 

```
docker ps 
```

Step 3: Log into the docker - contrail-command

```
docker exec -it contrail-command bash
```

Step 4: goto directory /var/tmp/contrail_cluster

```
[root@localhost contrail_cluster]# ls -lrt
total 0
drwxr-xr-x 3 root root 50 Jun  7 05:41 config
drwxr-xr-x 4 root root 90 Jun  7 05:41 edadd8ac-c7d9-4f6c-9a04-564477a97227
[root@localhost contrail_cluster]#
```


Step 5: you will find a cluster directory   - edadd8ac-c7d9-4f6c-9a04-564477a97227

```
cd edadd8ac-c7d9-4f6c-9a04-564477a97227
```

Step 6: find the instances.yml file 

```
[root@localhost edadd8ac-c7d9-4f6c-9a04-564477a97227]# ls
contrail-ansible-deployer  contrail-kolla-ansible  instances.yml
[root@localhost edadd8ac-c7d9-4f6c-9a04-564477a97227]#
```

Step 7: vi instances.yml file 

```
provider_config:
  bms:
    ssh_user: root
    ssh_pwd: c0ntrail123
```

Step 8 : Verify if the password you had provided here in this section - provider_config is correct for your target nodes.


Issue 3:  If you loose connectivity to compute node or If the Ansible playbook fails due to network restart is failing ( service network restart ) 

