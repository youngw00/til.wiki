Welcome to the til wiki!

## MQTT Broker on Raspberry Pi

ssh pi@x.x.x.x
pwd
mkdir mosquitto
cd mosquitto
wget http://repo.mosquitto.org/debian/mosquitto-repo.gpg.key
sudo apt-key add mosquitto-repo.gpg.key
cd /etc/apt/sources.list.d/
sudo wget http://repo.mosquitto.org/debian/mosquitto-wheezy.list
sudo apt-get update
sudo apt-get install mosquitto

service mosquitto status
ps -ef | grep mosquitto-wheezy.list
netstat -tln

sudo apt-get --purge remove mosquitto