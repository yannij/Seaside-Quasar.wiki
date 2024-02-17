## Install
Only the control machine needs Let’s Encrypt installed. The haproxy machine only needs the resulting certificates.

    sudo apt install curl jq certbot

## Configure
Replace <your-domain> with your domain name.

    sudo certbot certonly --manual --preferred-challenges=dns --manual-auth-hook /usr/local/bin/certbot-hetzner-auth.sh --manual-cleanup-hook /usr/local/bin/certbot-hetzner-cleanup.sh -d <your-domain> -d *.<your-domain>
    . . .
    Successfully received certificate.
    Certificate is saved at: /etc/letsencrypt/live/<your-domain>/fullchain.pem
    Key is saved at:         /etc/letsencrypt/live/<your-domain>/privkey.pem
