# raspadmin Installation guide

## Install the software

```git clone https://github.com/air01a/rpi_admin.git
cd rpi_admin
sudo ./installer
```

The software will install all needed packages, and will ask you few question :
```
Please enter the default home directory for user [ /opt/raspadmin ] :
Please enter the port [ 443 ] :
Use SSL [y/n] :
Do you have your own certificate [y/n] :
```

If you decide to use your own certificate, the installer will ask you the path to the certificate and the key. Otherwise, it will generates you a self-signed certificate, that will be used for the SSL server. In this case, your browser will warn you each time your try to connect...

At the end of the installation, the webinterface only permit to see the raspberry pi status. If you want to add more modules, follow this procedure :
```
cd modules
./installer
```

The installer will display the list of the available module and will ask you if you want to install them. 
Please visit the [modules wikipage](https://github.com/air01a/raspadmin/wiki/Module) to understand what are the roles of the different modules, and theirs requirements...


## Run it

`sudo service raspadmin start`

By default, only the user pi is authorized to use the webinterface. You can configure this in the file /etc/raspadmin/raspadmin.conf.