[TOC]

## Mounting server filesystem via SSH

When running Chipster server in a virtual machine, the host system can not see directly the filesystem inside the "virtual box". Logging into the system and running text editors inside the virtual machine quickly becomes tedious. 

There are several ways to access files at the server more conveniently, including shared folders, NFS, rsync and deploy scripts. However SFTP is often the easiest solution. The idea is to use SFTP (SSH file transfer protocol) to browse the server, just like you would browse files on your own workstation. To get started, you need to log into the server and check the IP address it is using. Following steps depend on your host operating system. 

  


### Setting up SFTP access in Linux

Setting up SFTP is dead easy in Linux. Of course this should not come as a surprise, as there is Ubuntu Linux running inside the virtual machine as well. 

  * Open file explorer 
  * Type into location bar: ssh://&lt;IP ADDRESS&gt;/opt/chipster 

Then you're done. Double click on files to edit them like you would do with local files. 

### Setting up SFTP access in Mac OS X

In OS X you can mount server filesystem (SSHFS), after you have added two additional packages. 

  * Download and install OSXFuse from http://osxfuse.github.com 
    * When installing, select MacFUSE Compatibility Layer option 
  * Download and install Macfusion from http://macfusionapp.org 
  * Open Macfusion application. 
  * Click on plus sign and select SSHFS. 
  * Set host to IP address of the virtual machine, username to _chipster_ and path to _/opt/chipster_. Click Ok. 

Now you are set. Click Mount to connect, give the password and right-click then select Reveal to open the server folder _/opt/chipster_ in Finder. 

  


### Setting up SFTP access in Windows

Windows has multiple different SSH/SFTP clients available. You are probably using one already, so it might be best to stick with it and connect following instruction below. 

  * Open your SFTP client 
  * When connecting, set host to IP address of the virtual machine, username to _chipster_ and path to _/opt/chipster_

If you don't have SSH/SFTP client installed yet, a good one is WinSCP (http://winscp.net). 
