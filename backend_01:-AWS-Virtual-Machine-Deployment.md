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

## Route53: Scalable DNS and Domain Name Registration 

### Requirements

### Procedures

### Maintenance