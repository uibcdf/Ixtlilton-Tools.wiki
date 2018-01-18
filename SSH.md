# From workstations to ixtlilton and return
```
# at the workstation with empty passphrase
ssh-keygen -t rsa
ssh-copy-id -i ~/.ssh/id_rsa.pub ixtlilton
```
```
# at ixtlilton
ssh-copy-id -i ~/.ssh/id_rsa.pub nauta
```