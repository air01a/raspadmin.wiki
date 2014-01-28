## Description

This module allow you to manage files on your Raspberry pi. Using it, you will be able to copy, move, upload or download files.

## Requirement
This module does not have special requirement. 

## Configuration

There is only one thing to configure for this module. You have to specify which directory you want to be able to access. The configuration file is /etc/raspadmin/filemanager.conf, and the option is "basedir". Write all the directories you want to manager, separated by a comma. 

```
[FILEMANAGER]
basedir=/media/disk1/multimedia,/media/disk2/
```

## Usage
The main page is the directory browser :

![FM1](http://www.parlonssecurite.com/raspadmin/filemanager.PNG)

You can explore the directories, and using the links, download, copy or delete files and directory

![FM2](http://www.parlonssecurite.com/raspadmin/filemanager3.PNG)

When you click on the "copy" button, the fill will be added on the select box at the bottom of the page. So, you will be able to copy or move it later in another directory. 

![FM3](http://www.parlonssecurite.com/raspadmin/filemanager4.PNG)

For that, just select it in the list box, and click on the associated button (copy or move). 

On this panel, you can also create a directory, or upload a file.

![FM4](http://www.parlonssecurite.com/raspadmin/filemanager2.PNG)
