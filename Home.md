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



IAM :
Identity access management 

AWS Certified Cloud Practitioner foundation --> this is fundamental foundation course
learn the jargons
learn the services

Amazon offers more than 240 services

Identity access managment  -https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html?icmpid=docs_iam_help_panel

video - https://explore.skillbuilder.aws/learn/course/120/play/459/introduction-to-aws-identity-and-access-management-iam

Identity - I 
Access - A
Management -M 

if you have the idetity I can give access to anything , if those access are given properly will be seen with help of management 

MFA - Multi Factor Authentication 
Add MFA for root user - Enable multi-factor authentication (MFA) for the root user to improve security for this account.



securely control individual and group access to your AWS resources 

User --> IAM --> AWS resources

Overview and use cases
users have to be authenticated before accessing the AWS resources
Users can authenticate themselves via
a. aws cli 
b. aws sdk's/ API 
c. AWS management console


IAM User --> IAM Groups  (helpful to manage permission for multiple IAM users where each member of the group will be provisioned with same permission policy)

after users is autheticated they have to be authorized 
you have to give permissions to User by creating a ploicy 
IAM Policies are documents in JSON format used to describe the permission within AWS
Policies define 
1. Who/What is authorized
2. Which tasks(s) are allowed 
3. Which conditons need to be met before authorization 
$. Resources to which auhtorized tasks are performed 

 

Example: Your company will be mangaging multiple AWS services from different departments
1. Creating groups for each departments (IAM Groups )
2. Create Policy and Assign it to the Groups ( IAM Policy--> IAM Groups)
3. Create IAM user and add them to each group of different departments ( + IAM Users )

IAM users , applications and services may assume IAM roles
IAM roles uses and IAM Policy for permissions


An IAM role is an identity you can create that has specific permissions with credentials that are valid for short durations. 
Roles can be assumed by entities that you trust.

A role is an IAM identity that you can create in your account that has specific permissions. An IAM role has some similarities to an IAM user.
Roles and users are both AWS identities with permissions policies that determine what the identity can and cannot do in AWS.
 However, instead of being uniquely associated with one person, a role can be assumed by anyone who needs it. 
 A role does not have standard long-term credentials such as a password or access keys associated with it. 
 Instead, when you assume a role, it provides you with temporary security credentials for your role session.

You can use roles to delegate access to users, applications, or services that don't normally have access to your AWS resources.
A user who assumes the role temporarily gives up their own permission instead take the permissio of the roles
Example: we wear many hats in order to perform differnet access
Sometimes Admin access is needed to perform Admin related action and IAM Users assumes the role of IAM Admin and gain access to designated AWS resources


IAM Is Global service
Zero stage before starting any Project in AWS
Users are your company and they can be grouped
Groups can ony contain users and not other groups ( only dev team and not mix dev team and market team)
But user can belong to multiple Groups


my IAM console :https://158128894826.signin.aws.amazon.com/console

Created a user --> gratned policies --> created a Group --> added user to group --> set the Group Policies --> set the user policies 
login as IAM user whenever you login next instead of Root user in AWS Amazon Console


Policies : 

Statement --> 
Sid --> identifier of the statmenent 
effect --> deny/allow

Principal : defines the accont/user role in which the policeis are defined 
Actions : define the kind of policies you wish to allow deny the AWS resources
Resources : REsources to which action is applied

{
    "Version": "2012-10-17", --> policy version 
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "directconnect:Describe*",
                "directconnect:List*",
                "ec2:DescribeVpnGateways",
                "ec2:DescribeTransitGateways"
            ],
            "Resource": "*"
        }
    ]
}


