## Description
This module is an simple interface to manage the pyload server.

pyLoad is a fast, lightweight and full featured download manager for many One-Click-Hoster, container formats like DLC, video sites or just plain http/ftp links. It aims for low hardware requirements and platform independence to be runnable on all kind of systems (desktop pc, netbook, NAS, router). Despite its strict restriction it is packed full of features just like webinterface, captcha recognition, unrar and much more.

## Requirement

This module is just a frontend of pyload, so Pyload must be installed. See the end of this page for installing pyload with the correct configuration.

## Configuration

The configuration file is located in /etc/raspadmin/pyload.conf. In theory, if you do not change the default pyload configuration, you juste have to fillin your user and your password in this file: 
```
[PYLOAD]
baseurl=http://127.0.0.1:8000/api/
login=**yourlogin**
password=**yourpassword**
start=service pyload start
stop=service pyload stop
```


## Usage

The first part of the pyload module page show you the files that are currently beeing downloaded. 
![pyload2](http://www.parlonssecurite.com/raspadmin/pyload2.PNG)

The next part allow you to see package states:
![pyload3](http://www.parlonssecurite.com/raspadmin/pyload3.PNG)

The following button ![pyload1](http://www.parlonssecurite.com/raspadmin/pyload4.PNG) reset the state (restart the download) of a package :

And this button ![pyload5](http://www.parlonssecurite.com/raspadmin/pyload5.PNG) delete the package:


If you click on the button "Add package", a popup will be displayed :

![pyload1](http://www.parlonssecurite.com/raspadmin/pyload1.PNG)

On this popup, you can add a package by setting up its name, and fill all the links.
If Pyload could not resolve the captcha by itself, a popup will be raised asking you to enter the captcha result:

![pyload1](http://www.parlonssecurite.com/raspadmin/captcha.PNG)

## Installation of pyload

### Installation of needed package
```
sudo apt-get install python-crypto python-pycurl python-imaging python-qt4 tesseract-ocr liblept3 unrar-free spidermonkey-bin
sudo pip install pyopenssl
```
### Download package
```
cd /tmp
wget http://download.pyload.org/pyload-v0.4.9-all.deb
sudo dpkg -i pyload-v0.4.9-all.deb
rm pyload-v0.4.9-all.deb
```
### Configuration
```
cd /usr/share/pyload/
sudo ./pyLoadCore.py --setup
```

```
Choose your Language / Wähle deine Sprache ([en], de, fr, it, es, nl, sv, ru, pl, cs, sr, pt_BR):
...
When you are ready for system check, hit enter.

## System Check ##
Python Version: OK
pycurl: OK
sqlite3: OK
pycrypto: OK
py-OpenSSL: OK
py-imaging: OK
tesseract: OK
PyQt4: OK
jinja2: OK
beaker: OK
JS engine: OK
```

```
Continue with setup? ([y]/n):

Do you want to change the config path? Current is /media/disk1/pyloadb
Change config path? (y/[n]):

Do you want to configure login data and basic settings?
Make basic setup? ([y]/n):
```

```
The following logindata is valid for CLI, GUI and webinterface.
Username [User]: **YOURUSER**
Password: **YOURPASSWORD**
Password (again): **YOURPASSWORD**
```

```
External clients (GUI, CLI or other) need remote access to work over the network.
However, if you only want to use the webinterface you may disable it to save ram.
Enable remote access ([y]/n): y

Language ([en], de, fr, it, es, nl, sv, ru, pl, cs, sr, pt_BR):
Downloadfolder [Downloads]:  /media/disk1/download
Max parallel downloads [3]:
Use Reconnect? (y/[n]):

Do you want to configure ssl?
Configure ssl? (y/[n]):

Do you want to configure webinterface?
Configure webinterface? ([y]/n):

Activate webinterface? ([y]/n):

Listen address, if you use 127.0.0.1 or localhost, the webinterface will only accessible locally.
Address [0.0.0.0]: 127.0.0.1
Port [8000]:

pyLoad offers several server backends, now following a short explanation.
Server ([builtin], threaded, fastcgi, lightweight): **threaded**

Setup finished successfully.
Hit enter to exit and restart pyLoad
```

```
sudo ./pyLoadCore.py
sudo update-rc.d pyload defaults
```