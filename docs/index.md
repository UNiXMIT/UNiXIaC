# [UNiXIaC](https://github.com/UNiXMIT/UNiXIaC)
# Ansible Semaphore Documentation

- [Overview](#overview)
- [AWS Instance Creation](#aws-instance-creation)
    - [Optional PU Installers (Windows ED/ES)](#optional-pu-installers-windows-edes)
    - [Additional Details](#additional-details)
- [Supported Products](#supported-os--products)
- [Stopping/Terminating Instances](#stoppingterminating-instances)
- [Troubleshooting](#troubleshooting)

## Overview
- **Effortless Automation:** Semaphore, a graphical user interface for Ansible, simplifies infrastructure provisioning. It enables the automatic creation and configuration of virtual machines, like AWS EC2 instances, through a user-friendly interface.  

- **On-Demand Infrastructure:** Semaphore and Ansible empower you to manage EC2 instances efficiently. You can easily spin up instances for testing purposes and terminate them directly from the AWS portal once testing is complete. This eliminates the need to maintain unnecessary instances, reducing costs and optimizing resource utilization.  

## AWS Instance Creation
1. After logging in, navigate to the 'Task Templates' in the nav bar on the left-hand side.   
![1](images/1.png)  

2. Along the top you will see a list of OS versions to filter tasks by OS. There is also a 'DB' filter for databases and other services.  
![2](images/2.png)  

3. To start a task, click the 'RUN' button on the right side of the row for the Task you want to execute.  
![3](images/3.png)  

4. You will now see a pop-up window showing 2 entry fields.  
    - VM Count - Number of duplicate EC2 instances to create (default=1). 
    - AWS Region - Region where you want the EC2 instance to be created. EU, US and AP (default=EU).   
![4](images/4.png)  

    > **NOTE:** Unless you are creating and testing new Tasks, there is no need to check any of the checkboxes at the bottom. Enabling them will cause the task to fail and/or run very slowly.   

5. A Task Console window will appear, while the EC2 instance is being created.  
   You can safely close the browser now or leave it open to monitor its creation. If you want to come back to the task later to check progress, take note of the Task number. When you return, open the Dashboard and click on the 'History' tab. The find your Task and click the Task number to re-open the Task console.  
![5](images/5.png)

6. Once the Task has completed and is marked as a 'Success', scroll to the very bottom of the Task console, and you will see the EC2 Instance details like public IP/DNS and database connection information.  
![6](images/6.png)

> **NOTE:** If it failed elsewhere in the script, report the issue (including the Task number) to an admin to check the problem.  

### Optional PU Installers (Windows ED/ES)
For Windows ED/ES builds, the task now supports optional extra PU installers from:

```
C:\MFInstallers\PU
```

How it works:
1. The task checks whether `C:\MFInstallers\PU` exists.
2. If the folder does not exist, the PU step is skipped.
3. If the folder exists but contains no `.exe` files, the PU step is skipped.
4. If the folder contains one or more `.exe` files, each installer is executed silently in a loop.

Execution order:
1. Base ED/ES install runs first.
2. Optional PU installers from `C:\MFInstallers\PU` run after the base install.

Usage:
1. Start the Windows ED/ES task.
2. After the instance and installer directories are created, upload any PU installer `.exe` files to `C:\MFInstallers\PU` using SFTP.
3. Ensure uploads are complete before the ED/ES install phase reaches the PU step.

Each PU installer is launched with quiet install arguments and writes a log file to the same folder.

### Additional Details
- Windows EC2 instances are accessible via RDP using the 'support' user and the usual password.  
- Linux EC2 Instances are accessible via SSH using the 'support' user and the usual password. 
> **NOTE:** If in doubt, try the usual password or contact an admin.  
- The DB tasks create services in Podman containers, running on RHEL EC2 Instances. They are meant for quick deployment of a service for testing, then they can be removed. More information about connection details etc. for services in those containers, can be found at https://unixmit.github.io/UNiXPod   
- Instances are created with a 120GB SSD, 2vCPUs, 16GiB Memory and 2.5 GHz Clock Speed (r5a.large).  
- Instances are created with your username, OS and products name as Instance name.  
- Tags are added to the instance to show what products have been installed and what installers were used.  
- Instances are all set to shut down at 8pm GMT to encourage users not to leave instances running for no reason. If an instance really needs to stay on longer, the auto shutdown can be disabled from either the task scheduler (Windows) or the root cron job (Linux).  
- Task completion/fail notifications are sent to the 'Ansible Semaphore' Teams channel (TM AMC Tech Supp > Ansible Semaphore). This channel can also be used to ask questions, post suggestions/improvements, report problems to an admin or to request a password reset.  

## Supported OS / Products
### Windows Server 2025
- ED/ES 11.0  
- AcuCOBOL-GT extend 11.0.0  

### Windows Server 2022
- ED/ES 6.0, 7.0, 8.0, 9.0 and 10.0  
- AcuCOBOL-GT extend 10.4.0, 10.4.1, 10.5.0 and 10.5.1  

### Windows Server 2019
- ED/ES 5.0  

### RHEL 9 AMD
- ED 8.0, 9.0, 10.0 and 11.0  
- AcuCOBOL-GT extend 10.4.0, 10.4.1, 10.5.0 and 10.5.1  

### RHEL 9 ARM
- ED 11.0   

### RHEL 10 AMD
- ED 11.0 (PU 3 +) and 12.0  
- AcuCOBOL-GT extend 11.0.0  

### RHEL 10 ARM
- ED 12.0  

### ROCKY 9
- ED 10.0 (PU 16 +) and 11.0 (PU 7 +)  
- AcuCOBOL-GT extend 10.5.1  

### ROCKY 10
- ED 12.0  
- AcuCOBOL-GT extend 11.0.0  

### SLES 15
- ED 9.0, 10.0, 11.0 and 12.0  
- AcuCOBOL-GT extend 10.4.0, 10.4.1, 10.5.0, 10.5.1 and 11.0.0  

### Ubuntu 22.04
- ED 9.0 and 10.0 
- AcuCOBOL-GT extend 10.4.0, 10.4.1, 10.5.0 and 10.5.1  

### Ubuntu 24.04
- ED 11.0 and 12.0  
- AcuCOBOL-GT extend 11.0.0

### Amazon Linux 2023
- ED 10.0 (PU 16 +), 11.0 (PU 7 +) and 12.0  
- AcuCOBOL-GT extend 11.0.0  

> **NOTE:** Patch Updates will be added as they become GA.  

### Licenses
ED/ES and AcuCOBOL-GT extend are all licensed, ready to use.  

### Security
ED/ES 7.0+ tasks will also install and setup ADLDS (Windows) OpenLDAP (Linux).  
The connection details are automatically added into ESCWA using the API.  

#### ADLDS
BASE DN - CN=Micro Focus,CN=Program Data,DC=local  
Authorized ID - CN=MFReader,CN=ADAM Users,CN=Micro Focus,CN=Program Data,DC=local  
LDAP URL - ldap://localhost:389  

#### OpenLDAP
BASE DN - cn=Micro Focus,dc=secldap,dc=com   
Authorized ID - cn=Manager,dc=secldap,dc=com  
LDAP URL - ldap://localhost:389  

### ODBC Drivers/Libraries
- SQL Server ODBC
- Oracle Instant Client 'Basic', 'ODBC', 'SQL*Plus', 'SDK' and 'Precompiler' packages  
- PostgreSQL ODBC
- DB2 ODBC 
- MQ Client

### VPN
- OpenConnect (Linux)

### Databases, etc.  
- DB2 11.5 Community Edition  
- IBM MQ 9.3 
- Informix 14.10 Developer Edition 
- MySQL Server 8 Community Edition 
- Oracle 23c FREE, 21c XE and 18c XE  
- PostgreSQL 16.1 
- Redis 7 
- SQL Server 2022, 2019 and 2017  
- Sybase 16.2 
- OpenLDAP for ES

For more information on the connection details etc.

## Stopping/Terminating Instances
Semaphore is only for the creation and initial configuration of AWS EC2 Instances. To stop, terminate or re-start instances you need to use the AWS portal.  

## Troubleshooting
### Connection Issues
AWS EC2 security groups act as virtual firewalls for your EC2 instances, controlling inbound and outbound traffic. They define which protocols, ports, and IP ranges can access your instances. Adding your external/public IP address allows you to connect to your EC2 instances securely by specifying that only traffic from your specific IP address is permitted, enhancing security by limiting access to trusted sources.  

To view the security groups attached to an EC2 instance, you can navigate to the AWS Management Console and follow these steps:  

1. Go to the EC2 dashboard.  
2. Select "Instances" from the left-hand navigation pane.  
3. Choose the EC2 instance you're interested in.  
4. Select the "Security" tab in the instance details pane.  
5. Below the header "Security groups" you'll see a list of security groups attached to the EC2 instance, along with their names and IDs.  

![7](images/7.png)

To add your external/public IP address to the security group:  

1. Click 'Edit inbound rules' -> 'Add rule'.  
2. Add your external/public IP address (appended with /32), Type 'All traffic' and a name for the rule.  
3. Click 'Save rules'.  

![8](images/8.png)

### Finding your Public IP Address
To find your public IP address:

1. In a command prompt, execute the following command:
    ```
    ssh ipv4.sshmyip.com
    ```
2. You should see your IP address returned in the format:
    ```
    >ssh ipv4.sshmyip.com
    {
    "comment": "##     Your IP Address is xxx.xxx.xxx.xxx (50847)     ##",
    "family": "ipv4",
    "ip": "xxx.xxx.xxx.xxx",
    "port": "50847",
    "protocol": "ssh",
    "version": "v1.3.0",
    "website": "https://github.com/packetsar/checkmyip",
    "sponsor": "Sponsored by ConvergeOne, https://www.convergeone.com/"
    }
    Connection to ipv4.sshmyip.com closed by remote host.
    Connection to ipv4.sshmyip.com closed.
    ```

> **NOTE:** HTTP(S) traffic on Rocket laptops is routed through a proxy, even when the device is not connected to the VPN. As a result, if you check your public IP address using a website in a browser, the IP address displayed may differ from the one used for SSH or RDP connections.

### Task fails with error 'Not authorized for images'
If a task fails with the following error, the AWS EC2 instance AMI number needs updating because Amazon has changed it. Contact an admin to have the AMI updated.  

```
Failed to create new EC2 instance: An error occurred (AuthFailure) when calling the RunInstances operation: Not authorized for images: [ami-0729cb43cbe3dbf3c]
```