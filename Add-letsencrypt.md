## Install
Only the control machine needs Let’s Encrypt installed. The haproxy machine only needs the resulting certificates.

    sudo apt install curl jq certbot

## Configure
Replace \<your-domain\> below with your domain name.

    DOMAIN=<your-domain>
    sudo certbot certonly --manual --preferred-challenges=dns \
        --manual-auth-hook /usr/local/bin/certbot-hetzner-auth.sh \
        --manual-cleanup-hook /usr/local/bin/certbot-hetzner-cleanup.sh \
        -d $DOMAIN -d *.$DOMAIN

    # set up .pem file for haproxy
    sudo mkdir /etc/haproxy/letsencrypt
    sudo cat /etc/letsencrypt/live/$DOMAIN/fullchain.pem /etc/letsencrypt/live/$DOMAIN/privkey.pem > /etc/haproxy/letsencrypt/$DOMAIN.pem
    sudo chmod go-rwx /etc/haproxy/letsencrypt/$DOMAIN.pem
    sudo systemctl restart haproxy
