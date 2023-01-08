https://aws.amazon.com/getting-started/cloud-essentials/?intClick=gsrc_navbar

ashwin9949@gmail.com
https://us-east-2.console.aws.amazon.com/console/home?region=us-east-2

Lionode.com
Linode - instance
[Ramp-Up_Guide_Cloud_Essentials.pdf](https://github.com/ashwin9949/iNeuron/files/10368848/Ramp-Up_Guide_Cloud_Essentials.pdf)

nanode - small machines

using putty to connect via ssh

Create Linode - use Ubuntu LTS (Long term support) --> Use Mumbai --> Nanodes--> Create Linode 

login using root user for the first time with the IP address from the nanode machine using putty (used to ssh to virtual hosts)
Putty--> accept the connections
![image](https://user-images.githubusercontent.com/51076815/211198627-bcc51fcd-398f-4d83-929b-d0dc678dbc89.png)



add a user since root can be compromised
putty:
root@localhost:/# adduser ashwin
Adding user `ashwin' ...
Adding new group `ashwin' (1000) ...
Adding new user `ashwin' (1000) with group `ashwin' ...
Creating home directory `/home/ashwin' ...
Copying files from `/etc/skel' ...
New password:
Retype new password:
passwd: password updated successfully
Changing the user information for ashwin
Enter the new value, or press ENTER for the default
        Full Name []: Ashwin
        Room Number []: 202
        Work Phone []: 8904885853
        Home Phone []: 7019635531
        Other []: 00
Is the information correct? [Y/n] y
root@localhost:/# getent passwd
ashwin:x:1000:1000:Ashwin,202,8904885853,7019635531,00:/home/ashwin:/bin/bash

sudo to user
su -l ashwin
root@localhost:/# su -l ashwin
ashwin@localhost:~$ pwd
/home/ashwin

delete user - deluser -r 'username'

softlink --> connected with each other
hardlinks --> connected to harddrive

if you remove the hardlink softlink turns red doesn't exist
![image](https://user-images.githubusercontent.com/51076815/211200623-d2209544-3caa-469e-8430-3ab27522bb34.png)

reading material for AWS cloud  practitioner certification :
https://explore.skillbuilder.aws/learn/course/external/view/elearning/9449/exam-prep-aws-certified-cloud-practitioner?trk=7625a020-4afb-4990-a453-69f0444e9ca5&sc_channel=el

videos:
1. # What is AWS ?. https://www.youtube.com/watch?v=a9__D53WsUs
More services than any other cloud computing . Widest variety of DB , you can leverage latest technologies to innovate and expand. Server less computing - Lambda . 
2. # Types of cloud computing:

Cloud computing is providing developers and IT departments **with the ability to focus on what matters most and avoid undifferentiated work like procurement, maintenance, and capacity planning**. As cloud computing has grown in popularity, several different models and deployment strategies have emerged to help meet specific needs of different users. 

Each type of cloud service, and deployment method, provides you with different levels of control, flexibility, and management. Understanding the differences between Infrastructure as a Service, Platform as a Service, and Software as a Service, as well as what deployment strategies you can use, can help you decide what set of services is right for your needs.

3. # Cloud Computing Models
There are three main models for cloud computing. Each model represents a different part of the cloud computing stack.
![image](https://user-images.githubusercontent.com/51076815/211208223-670feb73-f39e-4c5e-9302-a3d4575f336d.png)


## **Infrastructure as a Service (IaaS):**
Infrastructure as a Service, sometimes abbreviated as IaaS, contains the basic building blocks for cloud IT and typically provide **access to networking features, computers (virtual or on dedicated hardware), and data storage space.**

Infrastructure as a Service provides you with the highest level of flexibility and management control over your IT resources and is most similar to existing IT resources that many IT departments and developers are familiar with today.

## **Platform as a Service (PaaS)**
Platforms as a service **remove the need for organizations to manage the underlying infrastructure (usually hardware and operating systems) and allow you to focus on the deployment and management of your applications**. This helps you be more efficient as you don’t need to worry about resource procurement, capacity planning, software maintenance, patching, or any of the other undifferentiated heavy lifting involved in running your application.


## **Software as a Service (SaaS)**
Software as a Service **provides you with a completed product that is run and managed by the service provider**. In most cases, people referring to Software as a Service are referring to end-user applications. 

With a SaaS offering you do not have to think about **how the service is maintained or how the underlying infrastructure is managed; you only need to think about how you will use that particular piece of software**. A common example of a SaaS application is **web-based email where you can send and receive email without having to manage feature additions** to the email product or maintaining the servers and operating systems that the email program is running on.

[Ramp-Up_Guide_Cloud_Essentials.pdf](https://github.com/ashwin9949/iNeuron/files/10368849/Ramp-Up_Guide_Cloud_Essentials.pdf)
