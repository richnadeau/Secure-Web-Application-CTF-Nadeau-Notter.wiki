### Fix
Upgrade to Log4j 2.17.1 (Java 8), 2.12.4 (Java 7) and 2.3.2 (Java 6). Review https://logging.apache.org/log4j/2.x/security.html for mitigation and more information.

`sudo ln -s /opt/tomcat/apache-tomcat-9.0.45 /opt/tomcat/latest`?


****

### Scanning:
```
sudo -i
apt install unzip locate
updatedb
wget https://raw.githubusercontent.com/rubo77/log4j_checker_beta/main/log4j_checker_beta.sh -q -O - | bash 
```

***
  - https://logging.apache.org/log4j/2.x/log4j-appserver/index.html
  - https://tomcat.apache.org/tomcat-8.0-doc/logging.html