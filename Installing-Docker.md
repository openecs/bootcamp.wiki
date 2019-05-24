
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
      - apt-transport-https
      - ca-certificates
      - curl
      - gnupg-agent
      - software-properties-common
 
- name: add docker repository key
  apt_key:
    url: https://download.docker.com/linux/ubuntu/gpg
    state: present

- name: add the docker repository
  apt_repository:
    filename: docker.list
    repo: deb [arch=amd64] https://download.docker.com/linux/ubuntu xenial stable
    state: present

- name: install docker
  apt:
    update_cache: yes
    name: "{{ item }}"
    state: present
  loop:
    - docker-ce
    - docker-ce-cli
    - containerd.io

- name: restart the service
  systemd:
    daemon_reload: yes
    state: restarted
    name: docker    

- name: make sure the service is running
  systemd:
    state: started
    enabled: yes
    name: docker
```

## tasks/install_redhat.yml
```
# execute platform specific installation step

- name: install the required sytem packages
  apt:
    update_cache: no
    name: "{{ item }}"
    state: present
  loop:
      - apt-transport-https
      - ca-certificates
      - curl
      - gnupg-agent
      - software-properties-common
      - python-pip
 
- name: add docker repository key
  apt_key:
    url: https://download.docker.com/linux/ubuntu/gpg
    state: present

# repo saved to /etc/apt# cd sources.list.d
- name: add the docker repository
  apt_repository:
    filename: docker.list
    repo: deb [arch=amd64] https://download.docker.com/linux/ubuntu xenial stable
    state: present

- name: install docker
  apt:
    update_cache: yes
    name: "{{ item }}"
    state: present
  loop:
    - docker-ce
    - docker-ce-cli
    - containerd.io

- name: restart the service
  systemd:
    daemon_reload: yes
    state: restarted
    name: docker    

- name: make sure the service is running
  systemd:
    state: started
    enabled: yes
    name: docker      
```

## Run Playbook From CLI
```
ansible-playbook -i dev01, -u vagrant --private-key=~/.ssh/id_rsa docker-playbook.yml
```