## Vulnerability Information
### What is Log4j?

Apache’s Log4j software library used to log security and performance information.

### What is the Exploit?

Exploitation of Remote Code Execution (RCE) in versions 2.0-beta9 to 2.14.1. CVE-2021-44228 "JNDI features used in configuration, log messages, and parameters do not protect against attacker controlled LDAP and other JNDI related endpoints. An attacker who can control log messages or log message parameters can execute arbitrary code loaded from LDAP servers when message lookup substitution is enabled." (JNDI = Java Naming and Directory Interface)

## Proposed Solution
### Updating the Vulnerable Log4j Files
The scanner reveals and locates the log4j files that are affected by this vulnerability. 
For me this was:
```
[WARNING] [32 - vulnerable binary classes] /var/lib/docker/overlay2/e3df70f60e6d4f95f0d335a15284df414535b05315cdd82bc1c99fd0fb37f815/merged/usr/local/tomcat/webapps/ROOT/WEB-INF/lib/log41-core
-2. 14.1 gar

[WARNING] [81= vulnerable binary elasses]/var/lib/docker/overlay2/e3df70f60e6d4f95f0d335a15284df414535b05315cdd82bc1c99fd0fb37f815/diff/usr/local/tomcat/webapps/ROOT/WEB-INF/lib/log4j-core-2
114-1 jar
```

Begin an SSH connection to the Ubuntu box and elevate to root.
We'll need to download the updated versions of the log4j vulnerabilities from Apache's website:

```
cd /tmp
wget https://dlcdn.apache.org/logging/log4j/2.17.1/apache-log4j-2.17.1-bin.tar.gz
```

Now unzip the file and enter the directory:
```
tar -xf apache-log4j-2.17.1-bin.tar.gz
cd apache-log4j-2.17.1-bin
ls
```

This directory contains all the update-to-date versions of every log4j jar file.
![image](https://user-images.githubusercontent.com/59936853/155437849-4b9fc034-7f10-49e1-8da0-24aaaea11255.png)

The only one that we are interested in for this fix are: `log4j-core-2.17.1.jar` 

Move this file to the web application subfolder which contains the vulnerable file, as revealed by the scanner:
```
cp log4j-core-2.17.1.jar /var/lib/docker/overlay2/e3df70f60e6d4f95f0d335a15284df414535b05315cdd82bc1c99fd0fb37f815/diff/usr/local/tomcat/webapps/ROOT/WEB-INF/lib/

cp log4j-api-2.17.1.jar /var/lib/docker/overlay2/e3df70f60e6d4f95f0d335a15284df414535b05315cdd82bc1c99fd0fb37f815/merged/usr/local/tomcat/webapps/ROOT/WEB-INF/lib/

cd /var/lib/docker/overlay2/e3df70f60e6d4f95f0d335a15284df414535b05315cdd82bc1c99fd0fb37f815/diff/usr/local/tomcat/webapps/ROOT/WEB-INF/lib/
rm log4j-core-2.14.1.jar
```

Running the scanner again will show that the vulnerability is no longer detected. 
![image](https://user-images.githubusercontent.com/59936853/155440213-1f68e82b-0703-424f-b1ae-548d5203ad03.png)


**Reference:** https://logging.apache.org/log4j/2.x/security.html

### Scanning:
```
sudo -i
apt install unzip locate
updatedb
wget https://raw.githubusercontent.com/rubo77/log4j_checker_beta/main/log4j_checker_beta.sh -q -O - | bash 
```

