
# Manual Installation Steps
https://docs.docker.com/install/linux/docker-ce/ubuntu/

# CentOS

## Install the required packages
```
sudo apt-get update
sudo apt-get install \
	apt-transport-https \
	ca-certificates \
	curl \
	gnupg-agent \
	software-properties-common
```
	
## Add Docker's official GPG Key
```
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"
```   

## Install Docker CE Latest Version
```
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io
```

## Verify that Docker is Installed
```
sudo docker run hello-world
```

# CentOS

## Install required packages
```
sudo yum install -y yum-utils \
  device-mapper-persistent-data \
  lvm2
```  

## Add the Docker package repository
```
sudo yum-config-manager \
    --add-repo \
    https://download.docker.com/linux/centos/docker-ce.repo
```
## Install Docker CE
```
sudo yum install docker-ce docker-ce-cli containerd.io
```

## Start Docker
```
sudo systemctl start docker
```

# Using Ansible Playbook

## Create a playbook role boilerplate
```
cd ~/workspace/bootcamp/playbooks/roles
ansible-galaxy init docker
```

## tasks/main.yml
```
---
# tasks file for docker

- name: include OS specific install
  include: "install_{{ ansible_os_family | lower }}.yml"
```

## tasks/install_debian.yml
```
# execute platform specific installation step

- name: install the required sytem packages
  apt:
    update_cache: no
    name: "{{ item }}"
    state: present
  loop:
      - unzip
      - tree
```

## tasks/install_redhat.yml
```
# execute platform specific installation step

- name: install the required sytem packages
  yum:
    name: "{{ item }}"
    state: present
    update_cache: yes
  loop:
    - unzip
    - tree
```