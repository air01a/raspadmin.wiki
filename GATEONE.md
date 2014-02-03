## Description
This module just presents an interface to the GateOne Web SSH client program.

Gate One is a web-based Terminal Emulator and SSH client that brings the power of the command line to the web. It requires no browser plugins and is built on top of a powerful plugin system that allows every aspect of its appearance and functionality to be customized.

## Requirement

GateOne must be installed.

## Configuration

First, you must configure GateOne to activate the API authentication. For that, edit the file /etc/gateone/conf.d/20authentication.conf and change the line auth to set it ot API:

```
vim /etc/gateone/conf.d/20authentication.conf
#change 
"auth": "none" 
#by
"auth": "api" 
```
Then, you must create a new api key:
```
gateone --new_api_key
```

The new api will be stored in the file 30api_keys.conf :
```
cat /etc/gateone/conf.d/30api_keys.conf
"api_keys": {
                "YZmT2YTVhZDDsdqQsydsqdjkslqldjkqskldjqslkdjqsQSDZ": "OSsqlsSQkEZ1ENsdsqTg4MSQDSQWNissqaaaez"
            }
```

The last step is to put this api key in the file /etc/raspadmin/gateone.conf

```
[GATEONE]
port=443
user=pi
apikey=YZmT2YTVhZDDsdqQsydsqdjkslqldjkqskldjqslkdjqsQSDZ
secret=OSsqlsSQkEZ1ENsdsqTg4MSQDSQWNissqaaaez
autoconnectUrl=**@ip of your raspberry**
```

## Usage

The main page will open the SSH connection, nothing else to do :)