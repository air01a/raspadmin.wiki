## Description

This module is an interface to manager the NZBGet server, which provides you a simple way to download file via News server. NZBGet is a cross-platform binary newsgrabber for nzb files, written in C++. It supports client/server mode, automatic par-check/-repair and web-interface. NZBGet requires low system resources and runs great on routers, NAS-devices and media players.
## Requirement

This module is a frontend for NZBGet, so NZBGet must be installed. 

## Configuration
The configuration file is /etc/raspadmin/nzbget.conf. You must edit this file to set your nzbget user, password and protocol (http or https) as you defined it during nzbget installation. 

```
[NZBGET]
user=nzbget
password=_PASSWORD_
url=localhost:6791/xmlrpc
protocol=https
tmpdir=/tmp
start=service nzbget start
stop=service nzbget stop
```

## Usage

The module shows you information about current download (speed average, queue, ...): 
![NZ1](http://www.parlonssecurite.com/raspadmin/nzbget.PNG)

If you want to add a download, you just have to click on this button :
<p style="align: center">![NZ2](http://www.parlonssecurite.com/raspadmin/nzbget2.PNG)</p>

A popup will ask you for a package name (this name will be used for naming the directory in which the downloaded file will be stored) and a NZB file. 
<p style="align: center">![NZ3](http://www.parlonssecurite.com/raspadmin/nzbget3.PNG)</p>
