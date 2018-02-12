# Login with ssh

```
ssh -X -Y user@192.168.0.100
```

## Importing OpenGL

By default the X server does not import OpenGL.
The solution is

### Ubuntu

Edit the file /usr/share/lightdm/lightdm.conf.d/50-xserver-command.conf
```
[SeatDefaults]
# Dump core
xserver-command=X -core +iglx
```
After which you either reboot or Ctrl-Alt-F1, login, and 'sudo service lightdm restart'.

## Login via ssh without password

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
