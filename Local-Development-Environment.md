Having a local and isolated development sandbox environment is essential to practice DevOps automation and configuration. A local development sandbox will help you avoid some of these common DevOps problems.
* Stepping over each other in shared development environments
* Having different version of software or tools installed
* Taking too long to spin up and down virtual machines
* Having different configurations between development and production environments
* Not able to version control the DevOps tools and configurations.

With VirtualBox, Vagrant and Ansible, you can provision your local development environment the same way as production using the same software version and configurations. 

## Setting a Local Development Environment on Mac OS X  
1. Launch the Terminal in the Applications/Utilities folder or on the Launchpad
2. Install the XCode command line tools
```
xcode-select --install
```
This will install the entire XCode development toolkit package to the following directory.
```
/Library/Developer/CommandLineTools/
```
3. Install Homebrew, a Mac OS X package manager.
```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
It will install the following script and directories:
```
==> This script will install:
/usr/local/bin/brew
/usr/local/share/doc/homebrew
/usr/local/share/man/man1/brew.1
/usr/local/share/zsh/site-functions/_brew
/usr/local/etc/bash_completion.d/brew
/usr/local/Homebrew
==> The following new directories will be created:
/usr/local/bin
/usr/local/etc
/usr/local/include
/usr/local/lib
/usr/local/sbin
/usr/local/share
/usr/local/var
/usr/local/opt
/usr/local/share/zsh
/usr/local/share/zsh/site-functions
/usr/local/var/homebrew
/usr/local/var/homebrew/linked
/usr/local/Cellar
/usr/local/Caskroom
/usr/local/Homebrew
/usr/local/Frameworks
```
4. Download the bootcamp project from GitHub to install the DevOps toolchain defined in the Brewfile. Assume the workspace directory is already created.
```
cd ~/workspace
git clone https://github.com/openecs/bootcamp.git
cd bootscamp
brew bundle
```
Note, for High Sierra 10.13 or above, VirtualBox installation will fail unless you allow loading new system extension(s) in System Preferences > Security & Privacy. Click the "Allow" button and reinstall with the following command. In this case you will need to manually re-install VirtualBox and Vagrant.
```
brew cask install virtualbox
brew cask reinstall vagrant
```
5. With the toolchain installed, you can now provision your local development environment on VirtualBox.
```
cd ~/workspace/bootcamp
vagrant up
```
You should see the three VMs, dev01, dev02, and ops01 created and running. To connect to a VM,
```
cd ~/workspace/bootcamp
vagrant ssh dev01
```
6. To destroy the local development environment,
```
cd ~/workspace/bootcamp
vagrant destroy
```
You can customize your local development environment by changing the Vagrantfile provided in the downloaded repo. Then repeat step 5 to provision the environment again.

7. Finally, activate Docker by opening the Docker application from Launchpad to start and configuration. When done, you can run the docker commands like
```
docker ps
```
8. Provision the Ansible Control Machine (ops01) using Vagrant

Edit the Vagrantfile to uncomment the following lines
```
#    ops01.vm.provision "ansible" do |ansible|
#      ansible.playbook = "playbooks/ops-console.yml"
#    end  
```
Then
```
cd ~/workspace/bootcamp
vagrant up ops01 --provision
```

## Setting a Local Development Environment on Windows
1. Download and install Java 8
```
https://www.oracle.com/technetwork/java/javase/downloads/index.html
```
2. Install Gradle build tool for Java
```
https://docs.gradle.org/current/userguide/installation.html
```
3. Download and setup VirtualBox
```
https://www.virtualbox.org/wiki/Downloads
``` 
4. Install Git for Windows
```
https://git-scm.com/download/win
```
5. Install Vagrant
```
https://www.vagrantup.com/downloads.html
```
you must ensure that Hyper-V is not enabled on Windows. You can turn off the feature by running this Powershell command
```
Disable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V-All
```
6. Download the bootcamp project and provision the local development virtual machines (VMs). Open a Git for Windows command line window.
```
cd ~/workspace
git clone https://github.com/openecs/bootcamp.git
cd bootscamp
vagrant up
```
7. Install Ansible

While Ansible is not supported on Windows, it is very easy to get it up and running on VirtualBox using an Ubuntu VM.

```
cd ~/workspace
cd bootcamp
vagrant ssh <vm-name>|ops01
sudo apt-get update
sudo apt-get install software-properties-common
sudo apt-add-repository --yes --update ppa:ansible/ansible
sudo apt-get install ansible
```
8. Run an Ansible Playbook Locally
```
vagrant ssh <vm-name>|ops01
mkdir -p ~/workspace
cd ~/workspace
git clone https://github.com/openecs/bootcamp.git
cd bootcamp/playbooks
ansible-playbook --connection=local -i ops01, ops-console.yml
``` 