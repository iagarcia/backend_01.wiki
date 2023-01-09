**Objective**: To set up a HAProxy service and its stats site

# Requirements

Superuser permissions on a Red Hat machine

***

# Procedures

## Installation

Inside the machine run the following commands to install the service.

```
[ec2-user@ip-172-31-2-167 ~]$ sudo dnf install -y haproxy

[ec2-user@ip-172-31-2-167 ~]$ sudo systemctl enable haproxy
Created symlink /etc/systemd/system/multi-user.target.wants/haproxy.service → /usr/lib/systemd/system/haproxy.service.

[ec2-user@ip-172-31-2-167 ~]$ sudo systemctl start haproxy

[ec2-user@ip-172-31-2-167 ~]$ sudo systemctl status haproxy
● haproxy.service - HAProxy Load Balancer
     Loaded: loaded (/usr/lib/systemd/system/haproxy.service; enabled; vendor preset: disabled)
     Active: active (running) since Mon 2023-01-09 01:07:52 UTC; 3s ago
    Process: 13531 ExecStartPre=/usr/sbin/haproxy -f $CONFIG -f $CFGDIR -c -q $OPTIONS (code=exited, status=0/SUCCES>
   Main PID: 13533 (haproxy)
      Tasks: 2 (limit: 4384)
     Memory: 4.1M
        CPU: 21ms
     CGroup: /system.slice/haproxy.service
             ├─13533 /usr/sbin/haproxy -Ws -f /etc/haproxy/haproxy.cfg -f /etc/haproxy/conf.d -p /run/haproxy.pid
             └─13535 /usr/sbin/haproxy -Ws -f /etc/haproxy/haproxy.cfg -f /etc/haproxy/conf.d -p /run/haproxy.pid

Jan 09 01:07:52 ip-172-31-2-167.sa-east-1.compute.internal systemd[1]: Started HAProxy Load Balancer.
Jan 09 01:07:52 ip-172-31-2-167.sa-east-1.compute.internal haproxy[13535]: [WARNING]  (13535) : Server static/static>
Jan 09 01:07:52 ip-172-31-2-167.sa-east-1.compute.internal haproxy[13535]: [NOTICE]   (13535) : haproxy version is 2>
Jan 09 01:07:52 ip-172-31-2-167.sa-east-1.compute.internal haproxy[13535]: [NOTICE]   (13535) : path to executable i>
Jan 09 01:07:52 ip-172-31-2-167.sa-east-1.compute.internal haproxy[13535]: [ALERT]    (13535) : backend 'static' has>
Jan 09 01:07:53 ip-172-31-2-167.sa-east-1.compute.internal haproxy[13535]: [WARNING]  (13535) : Server app/app1 is D>
Jan 09 01:07:53 ip-172-31-2-167.sa-east-1.compute.internal haproxy[13535]: [WARNING]  (13535) : Server app/app2 is D>
Jan 09 01:07:53 ip-172-31-2-167.sa-east-1.compute.internal haproxy[13535]: [WARNING]  (13535) : Server app/app3 is D>
Jan 09 01:07:54 ip-172-31-2-167.sa-east-1.compute.internal haproxy[13535]: [WARNING]  (13535) : Server app/app4 is D>
Jan 09 01:07:54 ip-172-31-2-167.sa-east-1.compute.internal haproxy[13535]: [ALERT]    (13535) : backend 'app' has no>
```
Configure server stats. Modify the configuration file, only keep 

# Maintenance

```
[ec2-user@ip-172-31-2-167 ~]$ sudo firewall-cmd --permanent --zone=public --add-port=1936/tcp 
```