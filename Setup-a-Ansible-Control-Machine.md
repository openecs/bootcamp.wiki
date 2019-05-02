## About Ansible Control Machine
A machine with Ansible installed is call the control node. You can run commands and playbooks. However, you cannot use a Windows machine as a control node. Machines managed by the control node are called managed nodes. A list of managed nodes can be stored in a file call an inventory file. 

For the local development environment, we also install the following automation and monitoring tools.
* Jenkins
* Prometheus
* Grafana

## Setup and Installation

On a Mac OS laptop, edit the Vagrantfile to uncomment the following lines
```
#    ops01.vm.provision "ansible" do |ansible|
#      ansible.playbook = "playbooks/ops-console.yml"
#    end 
```
Then, use the Vagrant Ansible provision module to install Ansible, Jenkins, Prometheus, and Grafana on the control node.
```
vagrant up ops01 --provision
```

On a Windows machine, you will need to login to the control machine first. Then run the installation there.
```
vagrant ssh ops01

