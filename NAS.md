## Description
This modules are made to simplify the creation of Samba CIFS Share. These shares are accessible by windows station, allowing you to partage files easily on your network.

## Requirement
Samba must be installed :
```
sudo apt-get install samba samba-common-bin
```

## Configuration

```
[SHARE]
basedir=/media
sambaconffile=/etc/samba/smb.conf
workgroup=workgroup
netbiosname=NAS
serverdescription=NAS
templateglobal=/etc/raspadmin/samba/global.tpl
templateshare=/etc/raspadmin/samba/share.tpl
dbfile=/etc/raspadmin/samba/smbdb
```

## Usage
### User management

![user1](http://www.parlonssecurite.com/raspadmin/user1.PNG)
![user2](http://www.parlonssecurite.com/raspadmin/user2.PNG)
![user3](http://www.parlonssecurite.com/raspadmin/user3.PNG)
![user4](http://www.parlonssecurite.com/raspadmin/user4.PNG)
![user5](http://www.parlonssecurite.com/raspadmin/user5.PNG)

### Share management
![share1](http://www.parlonssecurite.com/raspadmin/share1.PNG)
![share2](http://www.parlonssecurite.com/raspadmin/share2.PNG)
![share3](http://www.parlonssecurite.com/raspadmin/share3.PNG)
![share4](http://www.parlonssecurite.com/raspadmin/share4.PNG)
