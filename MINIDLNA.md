## Description

This module give you the ability to manager the free software minidlna. MiniDLNA is server software with the aim of being fully compliant with DLNA/UPnP clients. The MiniDNLA daemon serves media files (music, pictures, and video) to clients on a network. Example clients include applications such as totem and xbmc, and devices such as portable media players, Smartphones, Televisions, and gaming systems (such as PS3 and Xbox 360).

## Requirement

THe minidlna server must be installed. On raspberry, it is very easy :

```
sudo apt-get install minidlna
```

## Configuration
All the configuratio is located in the file /etc/raspadmin/minidlna.conf
```
[MINIDLNA]
dbpath=/etc/raspadmin/minidlna/db
forcereload=/usr/sbin/service minidlna force-reload
stop=/usr/sbin/service minidlna stop
start=/usr/sbin/service minidlna start
check=/usr/sbin/service minidlna status
tpl=/etc/raspadmin/minidlna/minidlna.tpl
conffile=/etc/minidlna.conf
```

Normally, you do not have to change anything. If you want to edit some options of minidlna directly, do not do it on the file /etc/minidlna.conf. THis file will be overwritten by raspadmin each time you use it to modify a share. If you want to modify the conf, you have to do it on the configuration template located in /etc/raspadmin/minidlna/minidlna.tpl.


## Usage
There is not a lot of thing to say about this module. 
<center>![minidlna1](http://www.parlonssecurite.com/raspadmin/minidlna1.PNG)</center>

You can start the service with the button :
<center>![minidlna2](http://www.parlonssecurite.com/raspadmin/minidlna2.PNG)</center>

If the service is already started, the application will let you stop it or reload it (very usefull for reloading the configuration after making some change) :

<center>![minidlna3](http://www.parlonssecurite.com/raspadmin/minidlna3.PNG)</center>

The main windows show you all shares, and give you the possibility to delete them :

![minidlna4](http://www.parlonssecurite.com/raspadmin/minidlna4.PNG)

If you click on the button "Add Share", you will be able to browse the file directory. Where you will be in the good directory, just select the type of share you want to add (Music, Video, Photo or All) and click on the button "Share it":
<center>![minidlna5](http://www.parlonssecurite.com/raspadmin/minidlna5.PNG)</center>