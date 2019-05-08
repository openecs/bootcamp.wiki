To access multiple Github accounts, add the configuration entries in ~/.ssh/config. For example,

```
# Bootcamp account
Host github.com
    User openecs
    Hostname github.com
    PreferredAuthentications publickey
    IdentityFile ~/.ssh/id_rsa_openecs

# Personal account
Host github.com-issaclee
    User issaclee
    Hostname github.com
    PreferredAuthentications publickey
    IdentityFile ~/.ssh/id_rsa
```

If you don't have the SSH key pairs, you can generate one with the following command.
```
cd ~/.ssh
ssh-keygen -t rsa -b 2048 -C "<username>" -N "" -f id_rsa[_<username]>
```
Note, *[_username]* denotes optional.

To add the SSH public key to Github,

1. Login to Github
2. Click the "account" dropdown menu (upper right corner of the page), then select "Settings" 
3. Select "SSH GPG Keys" and click the "New SSH Key" button
4. Enter the key name and page the content of the SSH public key file (~/.id_rsa.pub)
