## Install
    sudo apt -y install haproxy
    systemctl status haproxy

## Configure
    # Replace /etc/haproxy/haproxy.cfg with ??? - scp, mv, chown
    # Copy files:
        /etc/haproxy/letsencrypt/
        /etc/haproxy/static/
    systemctl restart haproxy