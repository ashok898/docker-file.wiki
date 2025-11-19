[How to Install Docker on Ubuntu 24.04: A Step-by-Step Guide](https://tecadmin.net/how-to-install-docker-on-ubuntu-24-04/)

Login your any of the Linux machine 

Ubantu or Rhell or Amazon linux t2.macro

Ubantu
.On Ubuntu, the package named docker is not Docker Engine; it’s an old transitional or unrelated package (version 1.5-1build1). That’s why systemctl can’t find docker.service.
You need to install Docker CE (Community Edition) from Docker’s official repository instead. Here’s how to fix it:

🛠 Correct Installation of Docker Engine on Ubuntu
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

✅ Why this works
	• The docker package you installed is not Docker Engine.
	• The real Docker Engine comes from Docker’s official repo (docker-ce).
	• Once installed, you’ll have a proper docker.service managed by systemd.



root@ubuntu-vm:~# docker version
Client: Docker Engine - Community
 Version:           24.0.2
 API version:       1.43
 Go version:        go1.20.4
 Git commit:        cb74dfc
 Built:             Thu May 25 21:52:13 2023
 OS/Arch:           linux/amd64
 Context:           default

Server: Docker Engine - Community
 Engine:
  Version:          24.0.2
  API version:      1.43 (minimum version 1.12)
  Go version:       go1.20.4
  Git commit:       659604f
  Built:            Thu May 25 21:52:13 2023
  OS/Arch:          linux/amd64
  Experimental:     false
 containerd:
  Version:          1.6.21
  GitCommit:        3dce8eb055cbb6872793272b4f20ed16117344f8
 runc:
  Version:          1.1.7
  GitCommit:        v1.1.7-0-g860f061
 docker-init:
  Version:          0.19.0
  GitCommit:        de40ad0




To pull the images

docker pull  image name 
Ex: docker pull shaikmustafa/paytm:bus -->this image we can pull from dockerhub


To check the docker images

docker images

<img width="702" height="61" alt="image" src="https://github.com/user-attachments/assets/f3c6d625-9075-48fb-bc3c-8c67d15b5bf7" />

To create container from docker image
<img width="951" height="41" alt="image" src="https://github.com/user-attachments/assets/eedcb3a1-621d-4e30-84ed-3553baa662ca" />
<img width="1689" height="497" alt="image" src="https://github.com/user-attachments/assets/dc066218-32c8-4425-a926-35cf69174a61" />


To check the docker container
Docker ps

To check the docker container which is stopped state

Docker ps -a

To stop the docker container

Docker stop contaienr id

To start the container 

Docker start container id

<img width="1519" height="767" alt="image" src="https://github.com/user-attachments/assets/d6192486-da50-4547-bc47-e0d75e418fce" />

<img width="1173" height="1019" alt="image" src="https://github.com/user-attachments/assets/927940e8-3261-42e1-beb7-85e762f3a4e2" />

<img width="1721" height="778" alt="image" src="https://github.com/user-attachments/assets/f1d3e609-2b71-4779-a7ed-c7d2f08ffa0f" />

