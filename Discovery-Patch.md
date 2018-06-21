### Steps to patch

Login to the Control node of the cluster.
 
Get into the docker :      docker exec -it config_api_1 bash
 
File path for each.  :
 
All.yml :      /opt/contrail/fabric_ansible_playbooks/group_vars/all.yml
 
Main.yml :   /opt/contrail/fabric_ansible_playbooks/roles/fabric_namespace_read/tasks/main.yml
 
Device_info.py :  /opt/contrail/fabric_ansible_playbooks/library/device_info.py

main.yml -->  https://github.com/kratna888/OVS_Contrail/blob/master/main.yml

device_info.py  --> https://github.com/kratna888/OVS_Contrail/blob/master/device_info.py

all.yml    --> https://github.com/kratna888/OVS_Contrail/blob/master/all.yml


### Alternative patching method:

`docker cp main.yml config_api_1:/opt/contrail/fabric_ansible_playbooks/roles/fabric_namespace_read/tasks/main.yml`

`docker cp device_info.py config_api_1:/opt/contrail/fabric_ansible_playbooks/library/device_info.py`

`docker cp all.yml config_api_1:/opt/contrail/fabric_ansible_playbooks/group_vars/all.yml`