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

# Maintenance

## Set up stats page

The configuration file is located at `/etc/haproxy/haproxy.cfg`, keep `global` and `default` statements and replace the others with the following to provide the stats page in the path `/haproxy` for the `admin` user.

```
listen stats
        bind                    127.0.0.1:1936
        mode                    http
        log                     global

        maxconn                 10
        timeout client          100s
        timeout server          100s
        timeout connect         100s
        timeout queue           100s

        stats enable
        stats hide-version
        stats refresh           30s
        stats show-node
        stats auth              admin:pwd
        stats uri               /haproxy

frontend web_server
        mode                    http
        option                  httplog
        bind                    *:80
        acl haproxy_acl         path_beg /haproxy
        use_backend             haproxy_stats           if haproxy_acl
        default_backend         haproxy_stats

backend haproxy_stats
        mode                    http
        server haproxy_stats    127.0.0.1:1936 check
```
Then disable SELinux and restart the service.
```
[ec2-user@ip-172-31-2-167 ~]$ sudo setenforce 0

[ec2-user@ip-172-31-2-167 ~]$ sudo systemctl restart haproxy

[ec2-user@ip-172-31-2-167 ~]$ systemctl status haproxy
● haproxy.service - HAProxy Load Balancer
     Loaded: loaded (/usr/lib/systemd/system/haproxy.service; enabled; vendor preset: disabled)
     Active: active (running) since Mon 2023-01-09 02:09:06 UTC; 3s ago
    Process: 1371 ExecStartPre=/usr/sbin/haproxy -f $CONFIG -f $CFGDIR -c -q $OPTIONS (code=exited, status=0/SUCCESS)
   Main PID: 1373 (haproxy)
      Tasks: 2 (limit: 4384)
     Memory: 4.1M
        CPU: 19ms
     CGroup: /system.slice/haproxy.service
             ├─1373 /usr/sbin/haproxy -Ws -f /etc/haproxy/haproxy.cfg -f /etc/haproxy/conf.d -p /run/haproxy.pid
             └─1375 /usr/sbin/haproxy -Ws -f /etc/haproxy/haproxy.cfg -f /etc/haproxy/conf.d -p /run/haproxy.pid

```
Now you can visit `http://<SERVER_IP>/haproxy` to access the stats page.

![](https://github.com/iagarcia/backend_01/blob/main/documentation/HAProxy_stats.png)