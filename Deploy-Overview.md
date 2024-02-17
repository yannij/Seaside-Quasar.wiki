# Overview
A procedure to deploy and monitor a Seaside/Pharo based web application is described. Other options are possible, but the chosen set up consists of the following. On a Debian 12 Linux machine, multiple backend Seaside/Pharo images listen on different portno’s. An haproxy is used to spread connections across the backend servers. Ansible and cron is used to monitor the backend server status and restart them as necessary. Ansible is also used to update to a new Pharo image when required. Grafana and InfluxDB provide a dashboard view of system status.

# Pod Functions
For discussions purposes, here, the term “pod” will refer a deployment of one shard of an application. The full application might consist of multiple shards, deployed in different data centres that are geographically dispersed. The possible pod functions are:
* control
* app worker
* haproxy
* monitor

All of the functions can be installed on a single machine, if desirable.

## Function: control
## Function: app worker
## Function: haproxy
## Function: monitor
