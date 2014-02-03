## Description

This module is an interface to manager the NZBGet server, which provides you a simple way to download file via News server. NZBGet is a cross-platform binary newsgrabber for nzb files, written in C++. It supports client/server mode, automatic par-check/-repair and web-interface. NZBGet requires low system resources and runs great on routers, NAS-devices and media players.
## Requirement

## Configuration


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

![NZ1](http://www.parlonssecurite.com/raspadmin/nzbget.PNG)

![NZ2](http://www.parlonssecurite.com/raspadmin/nzbget2.PNG)

![NZ3](http://www.parlonssecurite.com/raspadmin/nzbget3.PNG)
