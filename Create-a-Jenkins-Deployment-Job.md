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




