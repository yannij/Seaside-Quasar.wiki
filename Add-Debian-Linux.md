## Allocate a new host machine
…depends on hosting service

## Set up users
Create a shared operator account: app, with no login. All application files are owned by this shared account. Files and directories allow group read/write.

Create developer/operator accounts: dev1, etc. These accounts use SSH only login (i.e. no password login), and have “sudo” permission.

### Commands
    sudo apt update && sudo apt -y upgrade
    adduser app
    adduser dev1
    usermod -a -G app dev1
    usermod -a -G sudo dev1
    cp -pr .ssh /home/dev1
    chown -R dev1:dev1 /home/dev1/.ssh
    # … more steps to turn off password login
    # As app user…
    ssh-keygen -b 4096
    ssh-copy-id user@host