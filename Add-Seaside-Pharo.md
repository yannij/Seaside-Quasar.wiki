## Copy files
Use "scp" to transfer files from development machine (i.e. home desktop) to control machine running on cloud provider.

Transfer the following directories and files:

    app/ansible
    app/bin
    app/deploy
    app/pharo
    app/scripts

To further configure the files, login as dev1, “sudo su - app”, to become app user.

## Starting Pharo/Seaside
A cron entry runs periodically to trigger an Ansible script. The script checks haproxy for status of Seaside servers, and restarts any that are down. Here are example crontab and Ansible files:

:::: crontab.txt ::::

    5 0 * * * /opt/xa/scripts/backup.sh # take a backup every day just past midnight
    */5 * * * * ansible-playbook /opt/xa/scripts/heal.yml >> /opt/xa/logs/heal.log 2>&1 &
    */2 * * * * /opt/xa/scripts/stats.sh > /dev/null 2>&1
    11,41 * * * * /opt/xa/scripts/gc.sh > /dev/null 2>&1

:::: heal.yml ::::

    ---
    - hosts: all
      become: false
      tasks:
        - name: Get haproxy stats
          shell: curl 'http://localhost:8888/stats/?stats;csv;' 2>/dev/null | grep 'www-backend,xa' | grep DOWN | cut -d"," -f2 | sed -e 's/xa//'
          register: results
    
        - name: Find web server processes by portno, and terminate them
          shell: fuser -n tcp -k -TERM 90{{ item }} || echo okay
          loop: "{{ results.stdout_lines }}"
    
        - name: Restart down servers
          shell:
            cmd: (/opt/xa/image/pharo /opt/xa/image/Pharo.image eval --no-quit ""DockerDeploy current runStartup. ZnZincServerAdaptor startOn":" 90{{item}}. NeoConsoleMetricDelegate startOn":" 17{{item}}"" < /dev/null >> /opt/xa/logs/{{item}}.log 2>&1) & disown
          args:
            executable: /usr/bin/bash
          async: 5
          poll: 0
          loop: "{{ results.stdout_lines }}"