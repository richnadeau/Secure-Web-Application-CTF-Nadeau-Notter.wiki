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
git clone https://github.com/christophetd/log4shell-vulnerable-app
```

### Setup the log4j website
```
docker run --name vulnerable-app --rm -p 8080:8080 /log4shell-vulnerable-app
```


```
docker-compose build
```