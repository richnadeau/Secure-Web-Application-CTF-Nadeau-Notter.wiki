### Install Docker
```
sudo apt install docker
sudo apt install docker-compose
```

### Install git
```
sudo apt install git
```

### Clone the repo for the log4j website sample
```
git clone https://github.com/cyberxml/log4j-poc
```

### Setup the log4j website
```
cd log4j-poc
```
* edit docker-compose.yml to addjust the environment variables as needed.
*   POC_ADDR is the address of the cve-poc container
*   LISTENER_ADDR is the address of the 'nc' listener e.g. the docker host
  * Ours was 192.168.1.100
* The listener IP address is the address of the machine on which you will run the netcat 'nc' listener
  * Ours was 192.168.1.101
* This can be the local IP of the docker hostmachine.
```
docker-compose build
```