# Introduction
My name is Nick Barker and I am an intern. I have been collaborating with my boss and we've started the development of a Beowulf Cluster. We have around 20 computers that were going to be sent to salvage but we instead re-purposed them to be used in the cluster. 3 computers have windows imaged onto them, the other 16 have CentOS imaged (sadly one PC's hardware died).

# The Hardware
Each one of the PC's are identical in every way except for serial numbers. They all have Core i5's and 8 GB of RAM on them. The computers that are in the cluster right now are running only CentOS. My computer that I've been working from (seeing that I'm leading development at the time) has a Xenon processor, 16 GB of RAM, and Windows 10 with the WSL (Windows Subsystem for Linux) Debian installed. To manage the devices, we have a Sophos Firewall that will assign IP's, an ASUS router in AP mode to handle the incoming traffic, and a ethernet switch with 24 ports on it. The ethernet switch is plugged into the ASUS router and allows me to connect to all of them over SSH.   

# The Architecture
The backbone of this project that I am using to be able to pass commands to all machines that do things like updating, creating directories, etc. is called Ansible. I used [this URL](https://tecadmin.net/install-ansible-on-debian-9-stretch/) to setup my environment for it and I will update the wiki to include a tutorial once I am finished with the entire project so that others can replicate it. The machines are running CentOS, as I said earlier and are all identical. Even though I am using Ansible, I still connect to the computers individually using OpenSSH. That is also how I created password-free login by exchanging the keys onto the node computers. 


