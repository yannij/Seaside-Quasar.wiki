## Install

    UBUNTU_CODENAME=jammy
    wget -O- "https://keyserver.ubuntu.com/pks/lookup?fingerprint=on&op=get&search=0x6125E2A8C77F2818FB7BD15B93C4A3FD7BB9C367" | sudo gpg --dearmour -o /usr/share/keyrings/ansible-archive-keyring.gpg
    ls -l /usr/share/keyrings/ansible-archive-keyring.gpg
    cat /usr/share/keyrings/ansible-archive-keyring.gpg
    echo "deb [signed-by=/usr/share/keyrings/ansible-archive-keyring.gpg] http://ppa.launchpad.net/ansible/ansible/ubuntu $UBUNTU_CODENAME main" | sudo tee /etc/apt/sources.list.d/ansible.list
    sudo apt update && sudo apt install ansible
    which ansible
    sudo su - ansible
    sudo su - app
    # set web servers
    vi /etc/ansible/hosts
    sudo su - app
    ansible all -m ping
    # set up SSH for app user (ansible uses ssh)
    cd ~app
    ssh-keygen -b 4096
    ssh-copy-id app@host
    ssh host