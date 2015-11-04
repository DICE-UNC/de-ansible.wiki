Install procedures

## Prerequisites

* Create an ansible user on all boxes, select a head node, generate ssh key, distribute public keys, needs sudo on all boxes
* install ansible on all boxes:  
**$ yum install ansible**
* install python prereqs on all boxes:  
**$ yum install python-simplejson python-httplib2 curl**
* on ansible head node clone de-ansible into the ansible home dir
* in your cloned de-ansible repo, install ansible requirements:  
**$ ansible-galaxy install --force -r requirements.yaml**
* create an ansible-vars dir under the ansible home dir to contain platform specific configs and inventories
* install and configure cas using our dfc-cas-overlay
* install postgres databases:  
**$ yum install http://yum.postgresql.org/9.4/redhat/rhel-6-x86_64/pgdg-centos94-9.4-2.noarch.rpm**

## Setup databases

* add group vars and inventories as expected by db-migrations.yaml
* underneath ansible-vars add inventory.yaml and vars.yaml


* run the systems playbook

```
ansible-playbook -i inventories/your_inventory.yaml -e @group_vars/your_groupvars systems.yaml
```
* run the db-creator playbook to create the users and schema for the various databases
note: if you're running local tests and are naughtily using passwordless-sudo: add the following line to your db VM's /etc/sudoers:

```
    %vagrant ALL = (postgres) NOPASSWD: ALL
```
