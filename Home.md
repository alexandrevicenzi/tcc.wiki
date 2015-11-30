Welcome to the TCC wiki!

## Requirements

- Python 3.4+
- Mosquitto MQTT Broker
- Redis
- MongoDB

## Setup

This setup is for Ubuntu 14

```sh
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 7F0CEB10
echo "deb http://repo.mongodb.org/apt/ubuntu trusty/mongodb-org/3.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.0.list

sudo apt-get update

sudo apt-get install -y mosquitto
sudo apt-get install -y mongodb-org
sudo apt-get install -y redis-server redis-tools
```

To start services (not needed):

```sh
sudo service mosquitto start
sudo service mongod start
sudo service redis-server start
```
