## Install

sudo apt install -y gnupg2 curl wget
#wget -qO- https://repos.influxdata.com/influxdb.key | apt-key add -
#curl -fsSL https://repos.influxdata.com/influxdb.key | gpg --dearmor -o /etc/apt/trusted.gpg.d/influxdb.gpg
sudo curl -fsSL https://repos.influxdata.com/influxdata-archive_compat.key|sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/influxdata.gpg
sudo add-apt-repository "deb https://repos.influxdata.com/debian stable main"
sudo echo 'deb [signed-by=/etc/apt/trusted.gpg.d/influxdata.gpg] https://repos.influxdata.com/debian stable main' | sudo tee /etc/apt/sources.list.d/influxdata.list
sudo apt update && sudo apt install influxdb2
sudo apt install influxdb2-client

## Hints
