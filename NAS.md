## Description
This modules are made to simplify the creation of Samba CIFS Share. These shares are accessible by windows station, allowing you to partage files easily on your network.

## Requirement
Samba must be installed :
```
sudo apt-get install samba samba-common-bin
```

## Configuration
The configuration file for this modules is /etc/raspadmin/nassamba.conf. Inside, you can define the workgroup, the netbios, ... Do not do modification on the file /etc/samba/smb.conf, this file will be overwritten by raspadmin. 
For security reason, you can define a basedir. This basedir define a directory that you can use for cifs shares. By default, the basedir is /media, so all your mount point for external drive will be available for sharing. 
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

You can add users that will be able to access the CIFS shares by clicking on the "Add user" Button.

![user1](http://www.parlonssecurite.com/raspadmin/user1.PNG)

These users won't be able to access your raspberry pi through SSH or direct login. They will be only used for the shares. All these users are in the system grou nas. So, if you want to manage the rights on the directory, you just have to set the correct right for this group. See the right management section for more information.
The panel for adding user is very simple, you have to set the username, the user comment and a password:

![user3](http://www.parlonssecurite.com/raspadmin/user3.PNG)

The page show you the list of all created users :

![user2](http://www.parlonssecurite.com/raspadmin/user2.PNG)

You can delete these users or modify theirs password with associated buttons.

### Share management
This page list all available shares. You can modify them or add a new one :
![share4](http://www.parlonssecurite.com/raspadmin/share4.PNG)

If you add a new share, a popup will allow you to browse the file directory. When you are in the directory you want to share, just click on the button "Share it":

![share2](http://www.parlonssecurite.com/raspadmin/share2.PNG)

Then, you have to set the name of the share, a comment (it will be display in Windows explorer), you can set different options and give the access to specific users (the first list is for Read Only, the second is for Write) :
![share3](http://www.parlonssecurite.com/raspadmin/share3.PNG)

To add a user, select it on the left list, and click on "Add user". 
