# Distributed comp tutorial

This is a practical guide for settings up an advanced server installation, where two separate nodes are running compute servers. All other server components are running on a third node. Let's call it a broker node, because it has both message broker and file broker running on it.

At first you have to decide how you want to handle the tools data. There are many ways to do this. You can repeat the most simple method on all nodes [Download tools package](TechnicalManual#download-tools-package), you may want to get a local copy of the package (see [Download tools package manually](TechnicalManual#download-tools-package-manually)) or setup a NFS server for storing only a single copy of the tools and mount it on all other nodes (read-only is enough). The last one makes it faster to start new compute servers, so let's go with that one. We'll setup the NFS server on the broker node.

## Start nodes

Install three virtual machines according to [Instructions for cloud (OpenStack)](TechnicalManual#instructions-for-cloud-openstack). Some steps can be skipped on two of them (which will be the compute nodes):

   * only outbound connections and administrative access needed in security groups
   * no need for the tools volume (will be mounted over NFS)
   * smaller data volume suffices, because there is no persistent data. For example 100 GB should be fine
   * floating IP address is not needed 
   
## Share tools   
   
Next we'll setup the tools share on the broker node. First, [Download tools package](TechnicalManual#download-tools-package). 

Install a NFS server

    sudo apt-get install nfs-kernel-server
    
Next job is to share the tools directory. This will give a read only access to everyone, but your security group should block any outside users.

    sudo bash -c 'echo "/mnt/tools *(ro,sync,no_root_squash,no_subtree_check)" >> /etc/exports'
    
Start the NFS server

    sudo service nfs-kernel-server start

Then on each compute node, open the file **/etc/fstab** and change the row containing "/mnt/tools" to this:

    BROKER_IP:/mnt/tools /mnt/tools nfs ro,hard,intr 0 0
    
Mount it

    sudo mount -a

## Configure roles

At this point, make sure the broker node works correctly as a single node installation. Start a client and run some tools. Continue only if everything works.

When the comp and file broker are running on the same machine, the input files are simply symlinked instead of copying. Now that comp is going to run on a different machine, we have disable this optimization. Open file **/opt/chipster/comp/conf/chipster-config.xml** and remove the following rows. You can do this on the broker node, because we are going to copy its config to compute nodes later. 

    <entry entryKey="local-filebroker-user-data-path">
    	<value>/opt/chipster/fileserver/file-root</value>
    </entry>     

Disable comp on the broker node. You can also edit the file **/opt/chipster/chipster** and remove the three rows starting with "run comp" to makes sure that the command **sudo service chipster** doesn't anymore start comp on this node.

    sudo service chipster-comp stop
    sudo rm /etc/init.d/chipster-comp
    
Disable all other components on each compute node. You can also edit the file **/opt/chipster/chipster** accordingly.

    sudo service chipster stop
    sudo rm /etc/init.d/chipster-activemq
    sudo rm /etc/init.d/chipster-auth
    sudo rm /etc/init.d/chipster-fileserver
    sudo rm /etc/init.d/chipster-manager
    sudo rm /etc/init.d/chipster-webstart
    
Run these commands on each compute node to copy a comp configuration file and a SSL/TLS trust store:
    
    cd /opt/chipster/comp    
    sudo -u chipster scp BROKER_IP:/opt/chipster/comp/conf/chipster-config.xml conf/chipster-config.xml
    sudo chown chipster:chipster security/client.ts
    sudo -u chipster scp BROKER_IP:/opt/chipster/comp/security/client.ts security/client.ts
    
Start comps

    sudo service chipster-comp start
    
## Next steps
    
Check that client starts and is able to run jobs. You can also restart all servers and check that correct services come up. Setting up the [Admin web](TechnicalManual#admin-web) offers a web based user interface for monitoring this multi node installation.

To make Admin web more useful, set up better hostnames for your nodes. Replace the current hostname "localhost.localdomain" with the new one also in files **/etc/hostname** and **/etc/hosts**.

    sudo hostname chipster-broker
    sudo nano /etc/hostname
    sudo nano /etc/hosts
    sudo service chipster restart         

Finally, you may want to automate the creation of compute nodes, so that you can easily adjust the size of your cluster. Then the easiest way to update compute nodes is simply to start new compute nodes from the new image and throw away the old ones. Automatic update script should still work on the broker node. 
