## Install
    sudo apt install -y gnupg2 curl wget
    #wget -qO- https://repos.influxdata.com/influxdb.key | apt-key add -
    #curl -fsSL https://repos.influxdata.com/influxdb.key | gpg --dearmor -o /etc/apt/trusted.gpg.d/influxdb.gpg
    #sudo curl -fsSL https://repos.influxdata.com/influxdata-archive_compat.key|sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/influxdata.gpg
    #sudo add-apt-repository "deb https://repos.influxdata.com/debian stable main"
    sudo echo 'deb [signed-by=/etc/apt/trusted.gpg.d/influxdata.gpg] https://repos.influxdata.com/debian stable main' | sudo tee /etc/apt/sources.list.d/influxdata.list
    sudo apt update && sudo apt install influxdb2
    sudo systemctl start influxdb && sudo systemctl enable influxdb
    sudo systemctl status influxdb
    sudo apt install influxdb2-client
    influx user list
    sudo influx setup

## Configure
    sudo influx auth create   --org $IFORG   --operator

## Hints
    export IFHOST=http://localhost:8086
    influx bucket create --host $IFHOST -o $IFORG -t $IFTOK --name test1

## Links
    https://docs.influxdata.com/influxdb/cloud/get-started/setup/?t=influx+CLI
    https://techviewleo.com/install-influxdb-2-and-telegraf-on-debian/
    Following for Debian 10/11:
        https://computingforgeeks.com/how-to-install-influxdb-on-debian-linux/

