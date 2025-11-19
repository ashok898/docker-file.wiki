In windows machine go to Settings > Apps > search windows features >if it's uncheck the Windows subsystem for linux click on check and restart the machine.

<img width="1766" height="947" alt="image" src="https://github.com/user-attachments/assets/5185e705-e1a7-482a-bcd4-11d2e457c25f" />


<img width="1376" height="930" alt="image" src="https://github.com/user-attachments/assets/c0def07a-c68d-4c5a-b825-a00e9d095843" />

Install Ubantu from microsoft store

<img width="1079" height="628" alt="image" src="https://github.com/user-attachments/assets/2c215ae6-765a-40d6-9d1a-e804a4baba58" />



Open the ubantu

<img width="1132" height="730" alt="image" src="https://github.com/user-attachments/assets/15c49668-84e0-4455-91f4-0882632bd71f" />




Thanks for clarifying, ASHOK. Here's what's happening:
🔍 Why It's Asking for a Password
Even if you didn’t manually set a password, most Linux systems require one for sudo access. During installation or setup (especially on WSL, cloud VMs, or custom images), the system may:
	• Assign a default password (which you might not know).
	• Leave the password blank, but still require one for sudo.
	• Disable sudo access for users without a password.

🧭 What You Can Do Next
✅ If You Have Console or Root Access
You can reset your password without knowing the current one:
	1. Open a root shell (if possible):
		○ If you're using WSL (Windows Subsystem for Linux), you can reset the password from PowerShell: 
wsl -u root

Then inside WSL: 
passwd ashok

Set a new password.
	2. If you're on a VM or physical machine, reboot into recovery mode or use a live CD to access root and run:
passwd ashok

🚫 If You Don’t Have Root Access
You won’t be able to use sudo or install packages until you:
	• Gain root access (via recovery, admin help, or cloud console).
	• Recreate the system with a known password and proper sudo privileges.

Let me know if you're using WSL, a cloud VM (like Azure), or a physical Linux machine—I can guide you through the exact steps for your setup.
<img width="1143" height="733" alt="image" src="https://github.com/user-attachments/assets/31b81213-6071-439f-87eb-9eac76c19ab4" />


We can use the password what ever we created new passwprd from poweshell

Username: ashok
Pasword:Lohin@898
<img width="1170" height="718" alt="image" src="https://github.com/user-attachments/assets/7903ca93-8004-49b6-a4d8-05853cad66b2" />


[How to Install Docker on Ubuntu 24.04: A Step-by-Step Guide](https://tecadmin.net/how-to-install-docker-on-ubuntu-24-04/)


 Correct Installation of Docker Engine on Ubuntu
	1. Remove the wrong package
sudo apt remove docker docker.io containerd runc
	2. Update your system
sudo apt update
sudo apt upgrade -y
	3. Install prerequisites
sudo apt install apt-transport-https ca-certificates curl software-properties-common -y
	4. Add Docker’s official GPG key
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
	5. Add Docker repository
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
	6. Update again
sudo apt update
	7. Install Docker CE
sudo apt install docker-ce docker-ce-cli containerd.io -y
	8. Start and enable Docker
	9. Sudo systemctl status docker
	10. sudo systemctl start docker
sudo systemctl enable docker
	11. Verify installation
sudo docker run hello-world



  153  sudo passwd ashok
  154  sudo apt install docker -y -->not working
  155  sudo apt update
  156  sudo apt upgrade -y
  157  docker version  -->it's showing on;y clinet
  158  sudo systemctl status docker -->not working
  159  sudo apt install docker -->not working
  160  sudo systemctl status docker-->not working
  161  sudo apt install apt-transport-https ca-certificates curl software-properties-common -y  -->working
  162  curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg  -->working
  163  echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null  -->working
  164  sudo apt update -->working
  165  sudo apt install docker-ce docker-ce-cli containerd.io -y  -->working
  166  sudo systemctl status docker  -->working
  167  docker version  -->working with clinet and server version

<img width="1010" height="645" alt="image" src="https://github.com/user-attachments/assets/56aa1db0-3757-48ae-ab15-a31229b32d82" />




To login docker hub 

docker login

Once we run this command it will generate   8 digits code and give one link aswell


[login.docker.com/activate](https://login.docker.com/activate)


We have to enter the code here

<img width="1185" height="775" alt="image" src="https://github.com/user-attachments/assets/81edad32-7448-49b1-87da-c1a3830c5868" />



[login.docker.com/device/success](https://login.docker.com/device/success)

<img width="1204" height="673" alt="image" src="https://github.com/user-attachments/assets/209235bb-1486-40d8-b933-8c4386242edc" />


I think before that we have create one account in docker hub

Download docker desktop in local machine

[Docker Desktop: The #1 Containerization Tool for Developers | Docker](https://www.docker.com/products/docker-desktop/)




<img width="1431" height="914" alt="image" src="https://github.com/user-attachments/assets/234bfeaa-b450-4e4d-8f76-759028d6e4fd" />
<img width="1719" height="558" alt="image" src="https://github.com/user-attachments/assets/6f422a2f-01f7-4c67-85b8-279616e4b71a" />
<img width="1284" height="417" alt="image" src="https://github.com/user-attachments/assets/5bf83df3-e242-4048-8ec7-3607aa18c0de" />






To pull the docker image


<img width="1092" height="310" alt="image" src="https://github.com/user-attachments/assets/d6b48b4f-2eb6-48db-b59b-f5fff39eded1" />
<img width="1796" height="597" alt="image" src="https://github.com/user-attachments/assets/fea472bd-793d-4308-9536-ea382644d97e" />







To remove the docker image


<img width="1129" height="72" alt="image" src="https://github.com/user-attachments/assets/78ef6b09-6cae-4fdb-90f5-a55a8805bef6" />



To create the docker container
<img width="816" height="45" alt="image" src="https://github.com/user-attachments/assets/01f478e4-13ea-41b6-8472-b5ae994f0d03" />



To start the docker container

<img width="1461" height="446" alt="image" src="https://github.com/user-attachments/assets/e8aa1df0-ac72-4198-a168-991b7fc01fb2" />


To login into docker container

<img width="816" height="49" alt="image" src="https://github.com/user-attachments/assets/d31e1575-062e-4fb9-8042-2beba118d41c" />


Dockerfile :
Docker file is a text file with instructions that tells Docker how to build a docker images.

There is set off Components

FROM: this is used to define a image
Ex: FROM registry.access.redhat.com/ubi8/ubi

LABEL: this is used to add description to the image
Ex:
LABEL version="1.0"
LABEL description="Sample RHEL Apache container"

MAINTAINER: this is sed to define author details
Ex: MAINTAINER Ashok <ashok@example.com>

COPY: this is used to copy files from host to container
  
Ex: COPY index.html $APP_HOME/index.html

ADD: this is used to copy files from host to container also it will download  the files from internet and send those files to container.

Ex: ADD sample.tar.gz /tmp/

RUN: this is used to perform the commands while we build the image .
Ex: 
RUN yum install -y httpd && \
    yum clean all

CMD: this is used to perform the commands while we run the image. 
Ex:
ENTRYPOINT ["/usr/sbin/httpd"]
CMD ["-D", "FOREGROUND"]

ENTRYPOINT: this is used to perform the commands while we run the image but it's high priority than CMD  and also Entrypoint will overwrite the values of CMD.

Ex:
ENTRYPOINT ["/usr/sbin/httpd"]
CMD ["-D", "FOREGROUND"]


EXPOSE: it is used to publish container port number
Ex:
# Expose HTTP port
EXPOSE 80

ENV: it is used to store variables and we can access those values in container but we can't overwrite those values in runtime and also we can say this is RUN time variable
 ex: 
ENV APP_HOME=/var/www/html \
    APP_AUTHOR="Ashok"

ARG: it is used to store variables but we can't access those values in container but we can overwrite those values in runtime and also we can call this as Build time variables 
Ex: ARG APP_VERSION=1.0

WORKDIR:  it is used to set a path inside the container , this will allow us directly into the path.

WORKDIR /test

# Set working directory
WORKDIR $APP_HOME

<img width="912" height="705" alt="image" src="https://github.com/user-attachments/assets/0cddeb25-a98e-46ea-816d-e314ff665e2b" />




Docker File

# Base image
FROM registry.access.redhat.com/ubi8/ubi

# Labels
LABEL version="1.0"
LABEL description="Sample RHEL Apache container"

# Maintainer (deprecated but included as requested)
MAINTAINER Ashok <ashok@example.com>

# Build-time arguments
ARG APP_VERSION=1.0

# Runtime environment
ENV APP_HOME=/var/www/html \
    APP_AUTHOR="Ashok"

# Set working directory
WORKDIR $APP_HOME

# Install httpd and clean cache first (stable layer)
RUN yum install -y httpd && \
    yum clean all

# Copy your site content after dependencies (changes here won’t rebuild install step)
# Ensure index.html exists in the build context; otherwise create it in a RUN step.
COPY index.html $APP_HOME/index.html

# Add archive example (demonstration)
ADD sample.tar.gz /tmp/

# Expose HTTP port
EXPOSE 80

# Use ENTRYPOINT for the executable, CMD for its default args
ENTRYPOINT ["/usr/sbin/httpd"]
CMD ["-D", "FOREGROUND"]