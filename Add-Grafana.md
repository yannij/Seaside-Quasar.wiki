## Install
    sudo apt install -y gnupg2 curl software-properties-common
    sudo curl -fsSL https://packages.grafana.com/gpg.key | sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/grafana.gpg
    sudo add-apt-repository "deb https://packages.grafana.com/oss/deb stable main"
    sudo apt update && sudo apt -y install grafana

## Configure
    systemctl status grafana-server
    systemctl start grafana-server
    systemctl status grafana-server
    systemctl enable grafana-server

    $ vi /etc/grafana/grafana.ini
    root:/etc/grafana# diff grafana.ini grafana.ini-orig 
    49d48
    < domain = <your-domain>
    58d56
    < root_url = %(protocol)s://%(domain)s:%(http_port)s/grafana
    62d59
    < serve_from_sub_path = true

    - browse to http://<your-domain>/grafana, which redirects to login
    - login with admin/admin, and then set a password when prompted
    - create an InfluxDB data connection, and set as default
      - choose query language Flux
      - http://<your-domain>:8086
      - Organization: $IFORG
      - Token: $IFTOK
    - import a dashboard (.json)
