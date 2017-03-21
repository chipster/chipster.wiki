# Distributed comp tutorial

This is a practical guide for setting up an advanced server installation, where two separate nodes are running compute servers. All other server components are running on a third node. Let's call it a broker node, because it has both message broker and file broker running on it.

Chipster itself is started from a virtual machine image, but all the analysis tools and databases come in separate package called tools. This tools package is quite big and thus the important question is to decide how to handle the tools.

   * The simplest alternative is to download the tools package again on every node ([Download tools package](TechnicalManual#download-tools-package)). Downloading takes from hours to days depending on your internet connection to Finland and you need 200 GB of space on every node for this.    
   * You can copy the tools package once to some server close to you and then copy it from there to all nodes. Copying it in local network will take an hour or two depending your disks' throughput and you still need enough space for it on every node. (see [Download tools package manually](TechnicalManual#download-tools-package-manually)) 
   * Setup a NFS server for storing only a single copy of the tools and mount it on all other nodes. It's enough to have a read-only access to these files. Starting new compute nodes is as fast as starting a virtual machine image and the compute nodes don't need disk space for the tools.
   
The last one makes it faster to start new compute servers, so let's go with that one. The tools package is needed on the compute nodes and on the file broker. Because our file broker is running on the broker node and we need the tools there anyway, it is a good place also for the NFS server.

There is another similar question about the users' datasets.

   * When the compute server and file broker are running on the same node, the compute server can access the datasets on the file broker directly. The virtual machine is configured in this way by default.
   * When the above optimization isn't explicitly configured, the compute nodes will download the input datasets from the file broker when starting a job and then upload the output datasets back to the file broker.
   * Both the compute server and file broker could have a shared read-write network disk. 
   
Here we go with the second option, because it's simple and secure. In this option, the compute node can access only the datasets that it needs, not all the datasets stored on the file broker.

## Start nodes

Install three virtual machines according to [Instructions for cloud (OpenStack)](TechnicalManual#instructions-for-cloud-openstack). Some steps can be skipped on two of them (which will be the compute nodes):

   * no need for the client connections in security groups
   * no need for the tools volume (will be mounted over NFS)
   * smaller data volume suffices, because there is no persistent data. For example 100 GB should be fine
   * floating IP address is not needed 
   
## Share tools   
   
Next we'll setup the tools share on the broker node. First, [Download tools package](TechnicalManual#download-tools-package). 

Install a NFS server

	sudo apt-get update
    sudo apt-get install -y nfs-server
    
Next job is to share the tools directory. This will give a read only access to everyone, but your security group should block any outside users.

    sudo bash -c 'echo "/mnt/tools *(ro,no_root_squash,no_subtree_check,fsid=0)" >> /etc/exports'
    
Restart the nfs server and check that it's running

	sudo systemctl restart nfs-server
    sudo systemctl status nfs-server

Then on each compute node, open the file **/etc/fstab** and change the row containing "/mnt/tools" to this (replace the BROKER_IP with the internal IP address of your broker node). If you don't remove the old row referring to the same mount point /mnt/tools, you only get some complaints in the syslog (run command **dmesg** to see it) and your new mount won't work.

    BROKER_IP:/ /mnt/tools nfs ro,hard,intr 0 0
    
Mount it

    sudo mount -va
    
If the files don't appear, try to reboot the server and update packages:

	sudo apt-get update
	sudo apt-get upgrade    

## Configure roles

Before we start configuring Chipster to work with multiple nodes, make sure the broker node works correctly as a single node installation. Start a client and run some tools. Continue only if everything works.

When the comp and file broker are running on the same machine, the input files are simply symlinked instead of copying. Now that comp is going to run on a different machine, we have to disable this optimization. Open file **/opt/chipster/comp/conf/chipster-config.xml** and remove the following rows. You can do this on the broker node, because we are going to copy its config to compute nodes later. 

    <entry entryKey="local-filebroker-user-data-path">
    	<value>/opt/chipster/fileserver/file-root</value>
    </entry>
    
The comp needs to know the address of the toolbox service. Open file **/opt/chipster/comp/conf/chipster-config.xml** (on the broker node, we'll copy it later). Chipster configuration files are divided in parts with **<configuration-module>** tags. Locate the **messaging** configuration module and add the following lines:
    
	<entry entryKey="toolbox-url" type="string" description="url of the toolbox service">
		<value>http://BROKER_IP:8084/toolbox</value>
	</entry>
	
The filebroker is configured with its public address so that clients can connect to it. If this public address isn't accessible from the comp servers, you have to tell the broker node's internal address for the comps. Add the following lines to the **comp** configuration module in file **/opt/chipster/comp/conf/chipster-config.xml** (on the broker node for now).  
	
	<entry entryKey="overriding-filebroker-ip" type="string" description="connect to filebroker using this ip address instead of its public address">
    	<value>BROKER_IP</value>
	 </entry>
	
By default the toolbox service listens only for the loopback (localhost) network interface. To change this, open file **/opt/chipster/toolbox/conf/chipster-config.xml** (on the broker node, because the toolbox will run there). Locate the **messaging** configuration module and add the following lines. Note that this configuration item has a double meaning: in the comp configuration file it means where the comp connects to, but here in the toolbox configuration file it defines the network interfaces the toolbox will listen.
    
	<entry entryKey="toolbox-url" type="string" description="url of the toolbox service">
		<value>http://BROKER_IP:8084/toolbox</value>
	</entry>         

Disable comp on the broker node. Edit the file **/etc/systemd/system/chipster.service** and comment out the following line by adding a hash (#) in front of it.

	#Wants=chipster-comp.service
	
Stop the comp, restart all chipster services and check that the comp won't start.

	sudo systemctl stop chipster-comp
	sudo systemctl restart chipster
	sudo /opt/chipster/chipster status
    
Disable all other components on each compute node.

	sudo systemctl stop chipster
	sudo systemctl disable chipster
	sudo systemctl enable chipster-comp
	sudo systemctl start chipster-comp
	sudo /opt/chipster/chipster status

Next we need to copy the comp configuration files from the broker to each comp. Unless you configure ssh access directly between the virtual machines, this requires a few steps. Copy files from the broker to your workstation:
 
	scp BROKER_IP:/opt/chipster/comp/conf/chipster-config.xml .
	scp BROKER_IP:/opt/chipster/comp/security/client.ts .
	
Copy files from your workstation to ubuntu's home directory of each comp:

	scp chipster-config.xml COMP_IP:
	scp client.ts COMP_IP:
	
And finally move the files to the correct location on each comp

	sudo mv chipster-config.xml /opt/chipster/comp/conf/
	sudo mv client.ts /opt/chipster/comp/security/	
    
Restart comps

    sudo systemctl restart chipster-comp
    
## Next steps
    
Check that client starts and is able to run jobs. You can also restart all servers and check that correct services come up. Setting up the [Admin web](TechnicalManual#admin-web) offers a web based user interface for monitoring this multi node installation.

To make Admin web more useful, set up better hostnames for your nodes. Replace the current hostname "localhost.localdomain" with the new one also in files **/etc/hostname** and **/etc/hosts**.

    sudo hostname chipster-broker
    sudo nano /etc/hostname
    sudo nano /etc/hosts
    sudo service chipster restart         

Finally, you may want to automate the creation of compute nodes, so that you can easily adjust the size of your cluster. Then the easiest way to update compute nodes is simply to start new compute nodes from the new image and throw away the old ones. Automatic update script should still work on the broker node.

## Distributing other components

These instructions can be applied almost directly for setting up a dedicated virtual machine for the manager or authentication components. Those components don't need tools or user's datasets, so you can simply skip those parts. Just start the node, copy configuration files and adjust right services to start on right nodes.

It is of course possible to run the file broker and the NFS server on a separate node also. In this case the original node of the message broker doesn't anymore need tools. When copying file broker's configuration and trust store, copy also its key store file in /opt/chipster/fileserver/security/filebroker.ks. Unlike other components, the file broker is accessed directly by clients, so the security groups of this machine must be configured to allow these connections (to port 8080 by default).

