## Setup OSGeoLive 13.0 Using Virtual Machine
* [Install and setup OSGeoLive 13.0 using Virtual Machine on Windows](https://github.com/Sandeep10021/mapmint/wiki/Setup-OSGeoLive-13.0)

## Setup Docker on OSGeoLive 13.0
* [Install and run docker on OSGeoLive 13.0](https://docs.docker.com/engine/install/ubuntu/)

## Setup ZOO-Project and MapMint using Docker
* Open the terminal and run the following commands

### Pull mapmint image from geolabs 
```
docker pull geolabs/mapmint
```

### Clone ZOO-Project Repository
```
sudo git clone https://github.com/ZOO-Project/ZOO-Project.git
cd ZOO-Project
```

* Update the content of ```docker-compose.yml``` inside ZOO-Project directory. [(Updated docker-compose.yml)](https://github.com/Sandeep10021/mapmint/blob/master/GSoC-21/Extra/docker-compose.yml)

* Now, update the content of ```main.cfg``` inside ZOO-Project/docker directory. [(Updated main.cfg)](https://github.com/Sandeep10021/mapmint/blob/master/GSoC-21/Extra/main.cfg)

### Clone MapMint Repository inside ZOO-Project Directory
```
git clone https://github.com/mapmint/mapmint.git
cd mapmint
git checkout gsoc
```

###  Build Docker Container 
```
sudo docker-compose up
```
### Test your ZOO-Project and MapMint Instance 
* Run the following url on your favorite browser to check if everything is setup correctly
```
ZOO-Project : localhost
MapMint : http://localhost/ui/Dashboard_bs
```

### To go to the Root Directory (Optional)
```
docker exec -it zooproject_zookernel_1 bash
```

