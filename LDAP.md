# Chipster authentication using LDAP

In simple cases of using LDAP, it may be enough to just enable the JAAS LdapLoginModule in the `chipster/auth/conf/jaas.config` file and provide it with the parameters which depend on your LDAP configuration. The line to uncomment or add to the config file is:

`com.sun.security.auth.module.LdapLoginModule sufficient userProvider="" authIdentity="" useSSL=true;`

See [JAAS LdapLoginModule](https://docs.oracle.com/javase/8/docs/jre/api/security/jaas/spec/com/sun/security/auth/module/LdapLoginModule.html) for more information about configuring the LdapLoginModule

**In the case where LDAP requires initial binding using a known service account you can use the class LdapExtLoginModule from the JBOSS project, as explained below:**

# Chipster authentication via LDAP with initial binding with service account using LdapExtLoginModule

## Revision history

* 24.11.2008: Original version (Oliver Heil)
* 24.07.2009: Minor changes in chipster version 1.3.0 (Oliver Heil)
* 11.7.2014: Small update to new wiki (Aleksi Kallio)
* 10.07.2015: New and easier procedure (Oliver Heil)
* 11.12.2018: still working with chipster 3.14

## Problem description

Every user with an account in our Active Directory Domain should be able to log into chipster using the Active Directory login credentials. The JAAS LdapLoginModule does not provide initial binding with a service account to the LDAP, but we can use LdapExtLoginModule from JBOSS.

## Remarks

  * Java contains a class LdapLoginModule, which does not support initial binding with a special LDAP user who has search rights in the directory. Therefore the class LdapExtLoginModule of JBOSS is utilized. 
  * JBOSS http://www.jboss.org/
  * This solution was tested with 
    * Chipster (VirtualBox installation) Version 3.1, 3.4, 3.8, 3.11, 3.14

## Solution:


1. Download [PicketBox](http://picketbox.jboss.org/), the JBoss Java Security Framework Community Project from here [http://picketbox.jboss.org/downloads](http://picketbox.jboss.org/downloads). At time of writing the current version was [PicketBox-3.0.0.Final.zip](https://repository.jboss.org/nexus/content/groups/public/org/picketbox/picketbox/3.0.0.Final/picketbox-3.0.0.Final.zip).

2. Download JBoss Logging, [The JBoss Logging Framework](http://mvnrepository.com/artifact/org.jboss.logging/jboss-logging). At time of writing the current version was [jboss-logging-3.3.0.Final.jar](http://central.maven.org/maven2/org/jboss/logging/jboss-logging/3.3.0.Final/jboss-logging-3.3.0.Final.jar).

3. Unpack picketbox-3.0.0.Final.zip into a directory of your choice and move jboss-logging-3.3.0.Final.jar into the same directory. In the following code examples we work with the directory /opt/chipster/ldap.

        cd /opt/chipster
        mkdir ldap
        cd ldap
        wget https://repository.jboss.org/nexus/content/groups/public/org/picketbox/picketbox/3.0.0.Final/picketbox-3.0.0.Final.zip
        wget http://central.maven.org/maven2/org/jboss/logging/jboss-logging/3.3.0.Final/jboss-logging-3.3.0.Final.jar
        unzip picketbox-3.0.0.Final.zip

4. Edit wrapper.conf of Chipster auth component (chipster/auth/conf/wrapper.conf)
    
        # Java Classpath (include wrapper.jar) Add class path elements as
        # needed starting from 1
        wrapper.java.classpath.1=../shared/lib/*.jar
        wrapper.java.classpath.2=/opt/chipster/ldap/*.jar

5. Edit jaas.config of Chipster auth component (chipster/auth/conf/jaas.config)
    
        / **Login Configuration for Chipster**
        Chipster {
          /* fi.csc.microarray.auth.SimpleFileLoginModule sufficient passwdFile="users"; */
          /* fi.csc.microarray.auth.UnixCryptLoginModule sufficient passwdFile="chipster_shadow"; */
          org.jboss.security.auth.spi.LdapExtLoginModule REQUIRED
          java.naming.provider.url="ldap://your.ldap.server:389"
          bindDN="your_active_directory_name\\your_ldap_search_user"
          bindCredential="your_ldap_search_user_password"
          baseCtxDN="OU=your_ou,DC=some_more,DC=your_domain,DC=com"
          baseFilter="(&(objectClass=user)(cn={0}))"
          rolesCtxDN="OU=your_ou,DC=some_more,DC=your_domain,DC=com"
          roleFilter="(&(objectClass=user)(cn={0}))"
          roleAttributeID="memberOf"
          allowEmptyPasswords="false";
        };

    The above LDAP information is very specific. You need to know your information to access your LDAP service. To explore and learn about the required LDAP search strings and DNs the tool "LDAP Browser" from LDAPSOFT (http://www.ldapsoft.com) showed to be of great help.

    Here is another known ldap configuration for jass.config (thanks to Pavel Fibich):

        / **Login Configuration for Chipster**
        Chipster {
          org.jboss.security.auth.spi.LdapExtLoginModule REQUIRED
          java.naming.provider.url="ldap://your.ldap.server.cz:389"
          baseCtxDN="ou=People,dc=perun,dc=cesnet,dc=cz"
          rolesCtxDN="ou=People,dc=perun,dc=cesnet,dc=cz"
          bindDN="perunUserId=12345,ou=People,dc=perun,dc=cesnet,dc=cz"
          bindCredential="PASSWORD_FOR_SERVICE_ACCOUNT_LINE_ABOVE"
          baseFilter="(&(memberOfPerunVo=21)(login;x-ns-einfra={0}))"
          roleFilter="(&(memberOfPerunVo=21)(login;x-ns-einfra={0}))"
          roleAttributeID="memberOf"
          allowEmptyPasswords="false";
        };

6. Restart Chipster 

Relevant Chipster log files to look for errors and problems are 

    auth/logs/wrapper.log 
    auth/logs/chipster.log 
    auth/logs/security.log 