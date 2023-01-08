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



[Ramp-Up_Guide_Cloud_Essentials.pdf](https://github.com/ashwin9949/iNeuron/files/10368849/Ramp-Up_Guide_Cloud_Essentials.pdf)
