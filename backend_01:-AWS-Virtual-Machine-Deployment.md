These instructions are for deploying a AWS virtual machine accessible by domain name. The used services are AWS EC2, for set up a virtual machine, and AWS Route53, to register a domain name.

## EC2: Virtual Servers in the Cloud

**Objective**: To set up an SSH-accessible virtual machine with static IP.

### Requirements

An account and permissions are required to use the AWS services (Check the billing options). 

### Procedures

Select "Launch instances" in AWS EC2 interface.
![](https://github.com/iagarcia/backend_01/blob/main/documentation/EC2_1_interface.png)

Complete with the required data.
![](https://github.com/iagarcia/backend_01/blob/main/documentation/EC2_2_launchinterface.png)

1. Select an operating system (e.g. Red Hat).

![](https://github.com/iagarcia/backend_01/blob/main/documentation/EC2_3_SO.png)

2. Select an instance type (e.g. t2.micro), watch out with pricing.

![](https://github.com/iagarcia/backend_01/blob/main/documentation/EC2_4_instancetype.png)

3. Select a key pair. If you don't have one, create it in "Create new key pair"

![](https://github.com/iagarcia/backend_01/blob/main/documentation/EC2_5_keypair.png)

then select it. This key is downloaded to the download directory, it is important to access the virtual machine.

![](https://github.com/iagarcia/backend_01/blob/main/documentation/EC2_6_createkey.png)

4. Create a security group with allowed traffic on ports 22, 80, and 443. This allows communication via SSH, HTTP and HTTPS protocols respectively.

![](https://github.com/iagarcia/backend_01/blob/main/documentation/EC2_7_network.png)

5. Declare the storage.

![](https://github.com/iagarcia/backend_01/blob/main/documentation/EC2_8_storage.png)

6. Select on "Launch" to create the EC2 instance.

![](https://github.com/iagarcia/backend_01/blob/main/documentation/EC2_9_launch.png)

If everything is OK, then:

![](https://github.com/iagarcia/backend_01/blob/main/documentation/EC2_10_confirmation.png)

Now you can "View all instances". The virtual machine has been created, but the IP is dynamic.

![](https://github.com/iagarcia/backend_01/blob/main/documentation/EC2_11_instance.png)

Set up a public Elastic IP, so select "Allocate Elastic IP Address".

![](https://github.com/iagarcia/backend_01/blob/main/documentation/EC2_12.png)

Just "Allocate"

![](https://github.com/iagarcia/backend_01/blob/main/documentation/EC2_13.png)

and then an Elastic IP address has been allocated, now you can "Associate this Elastic IP address" with the virtual machine.

![](https://github.com/iagarcia/backend_01/blob/main/documentation/EC2_14.png)

Select the instance ID and its Private IPv4 address

![](https://github.com/iagarcia/backend_01/blob/main/documentation/EC2_15.png)

then the Elastic IP address has been associated with the instance.

![](https://github.com/iagarcia/backend_01/blob/main/documentation/EC2_16.png)

Now that your EC2 instance has an Elastic IP, notice that the public IP has also changed.

![](https://github.com/iagarcia/backend_01/blob/main/documentation/EC2_17.png)


### Maintenance

To access the virtual machine:
```
[iagarcia@workstation  ~] $ mkdir AWS
[iagarcia@workstation  ~]$ cd AWS
[iagarcia@workstation  AWS] $ cp ~/Download/iagarciaVM_key.pem .
[iagarcia@workstation  AWS] $ chmod 400 iagarciaVM_key.pem
[iagarcia@workstation  AWS] $ ssh -i iagarciaVM_key.pem ec2-user@18.229.94.27
[ec2-user@ip-172-31-2-167 ~]$ uname -snro
Linux ip-172-31-2-167.sa-east-1.compute.internal 5.14.0-162.6.1.el9_1.x86_64 GNU/Linux
```
Check storage and memory
```
[ec2-user@ip-172-31-2-167 ~]$ df -h --total
Filesystem      Size  Used Avail Use% Mounted on
devtmpfs        4.0M     0  4.0M   0% /dev
tmpfs           381M     0  381M   0% /dev/shm
tmpfs           153M  4.4M  149M   3% /run
/dev/xvda4       30G  1.4G   28G   5% /
/dev/xvda3      495M  151M  345M  31% /boot
/dev/xvda2      200M  8.0K  200M   1% /boot/efi
tmpfs            77M     0   77M   0% /run/user/1000
total            31G  1.5G   30G   5% -
[ec2-user@ip-172-31-2-167 ~]$ free -h
               total        used        free      shared  buff/cache   available
Mem:           761Mi       235Mi       472Mi       5.0Mi       167Mi       526Mi
Swap:             0B          0B          0B
[ec2-user@ip-172-31-2-167 ~]$ top -bn1 | grep Mem
MiB Mem :    761.6 total,    472.4 free,    235.6 used,    167.7 buff/cache
MiB Swap:      0.0 total,      0.0 free,      0.0 used.    526.0 avail Mem
```
Add an authorized key
```
[iagarcia@workstation AWS]$ cp ~/.ssh/id_rsa.pub mykey.txt
[iagarcia@workstation AWS]$ scp -i iagarciaVM_key.pem mykey.txt ec2-user@18.229.94.27:~
[iagarcia@workstation AWS] $ ssh -i iagarciaVM_key.pem ec2-user@18.229.94.27
[ec2-user@ip-172-31-2-167 ~]$ cat mykey.txt >> .ssh/authorized_keys
[ec2-user@ip-172-31-2-167 ~]$ exit
[iagarcia@workstation  AWS] $ ssh ec2-user@18.229.94.27
```

## Route53: Scalable DNS and Domain Name Registration 

### Requirements

### Procedures

### Maintenance