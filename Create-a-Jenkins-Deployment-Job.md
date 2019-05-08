## Add Credentials to Jenkins

Login to Jenkins and select Credentials->System->Global credentials (unrestricted)

(http://localhost:8080/credentials/store/system/domain/_/)

Then click "Add Credentials" link to add the following SSH keys 

* Vagrant user SSH key (ie, ~/.ssh/id_rsa)
* Github user SSH key (ie, ~/.ssh/id_rsa)

```
Kind: SSH Username with private key
ID: vagrant
Description: VM SSH key
Username: vagrant
Private Key: Enter directly ( and paste the content of ~/.ssh/id_rsa)
```

If you use a different key different than above for Github, repeat the step above. The ID and user name should be matched with the Githud username.

## Installing  Plugins

We'll need to install the following plugins in order to create a parameterized job. You should have select to install the recommended plugins when installing or activating Jenkins the first time.
* Active Choice (uno-choice)
* Ansible (ansible)

## Create the Deployment Job

1. Create an "Applications" folder. Click "create new jobs". Then enter and select the following.
```
Enter an item name: applications
Select "Folder"
```
Then, click the "OK" button then enter
```
Display Name: Applications"
```
Click the "Save" button

Groovy script to get the Jenkins Global environment properties, VALID_ENV. 

Script:
```
import jenkins.model.*

def envVars = Jenkins.instance.getGlobalNodeProperties()[0].getEnvVars()

return envVars['VALID_ENV'].tokenize(',')
```
Fallback Script:
```
return ['local']
```

