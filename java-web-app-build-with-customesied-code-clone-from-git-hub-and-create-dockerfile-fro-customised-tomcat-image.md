https://github.com/ashok898/one.git

My development team  pushed the entire code to github the above link is the git hub repository of where the code was sored 

The code was placed on  master branch

The above app configured on  javabased code 

So we have to test those code and and need to extension of that code

git clone https://github.com/ashok898/one.git

195  git clone https://github.com/ashok898/one.git

 97  cd one

 200  git checkout master
  201  git branch
  206  sudo apt update
  207  sudo apt install openjdk-17-jdk -y
  215  java --version
   220  sudo dpkg --configure -a
  221  sudo apt upgrade -y
  223  sudo apt install openjdk-17-jdk -y
  215  java --version

Intall maven latest version
  234  wget https://dlcdn.apache.org/maven/maven-3/3.9.11/binaries/apache-maven-3.9.11-bin.tar.gz
  235  tar -xvzf apache-maven-3.9.11-bin.tar.gz
  236  sudo mv apache-maven-3.9.11 /opt/maven
  237  export M2_HOME=/opt/maven
  238  export PATH=$M2_HOME/bin:$PATH
  239  source ~/.bashrc
  240  mvn -version
  245  mvn clean package

root@ubuntu-vm:~/dockerfilescripts/one# mvn clean package

[INFO] Scanning for projects...
[INFO]
[INFO] -------------------------< in.javahome:myweb >--------------------------
[INFO] Building Java Home myweb 8.7.3
[INFO]   from pom.xml
[INFO] ------------------------------

<img width="902" height="222" alt="image" src="https://github.com/user-attachments/assets/a08117aa-7508-4296-a5f1-45f6ad3cdad7" />

  

246  ll

<img width="1110" height="244" alt="image" src="https://github.com/user-attachments/assets/28ddb2ee-ffc7-4864-82ff-0b27c9689626" />


Once we run mvn clean package it will create one target folder inside the target folder one .war will crate

  247  ll target/

<img width="703" height="143" alt="image" src="https://github.com/user-attachments/assets/fc545b32-951a-4d33-a8f1-fe684012b792" />



Now create a Dockerfile 
  248  vim Dockerfile


In this docker file I have used tomcat as webserver  for the image 
And exposse the containerport
And copy the tomcat-user.xml file from host to container which s tomcat server default path to store the username and password -->/usr/local/tomcat/conf/
And copy the .war file from host where I build the web app ( mvn clean package) to get .war extension   to tomcat container default path /usr/local/tomcat/webapps/root.war

<img width="863" height="414" alt="image" src="https://github.com/user-attachments/assets/67416f0c-a9f3-4cd3-bc2e-1c91d9a11290" />



  259  docker build -t javaapp:withpassword .

<img width="1612" height="403" alt="image" src="https://github.com/user-attachments/assets/a48a0a48-e067-479b-bbdf-8cb2d63308d8" />


  260  docker run -itd --name javacontainerpasswd -p 2222:8080 javaapp:withpassword


<img width="1576" height="870" alt="image" src="https://github.com/user-attachments/assets/078c10e1-1701-4371-befe-188a78d5b04a" />






  261  history



To install the latest version of Apache Maven on Ubuntu, download it directly from Apache’s official CDN and configure it manually. This ensures you get the newest release (currently Maven 3.9.11).

🚀 Step-by-Step: Install Maven 3.9.11 on Ubuntu
1. Download Maven from Apache CDN
wget https://dlcdn.apache.org/maven/maven-3/3.9.11/binaries/apache-maven-3.9.11-bin.tar.gz
	✅ This is the official and up-to-date source. Avoid outdated links that return 404 errors.
2. Extract and Move to /opt
tar -xvzf apache-maven-3.9.11-bin.tar.gz
sudo mv apache-maven-3.9.11 /opt/maven
3. Configure Environment Variables
Add these lines to your shell config file (~/.bashrc, ~/.zshrc, etc.):
export M2_HOME=/opt/maven
export PATH=$M2_HOME/bin:$PATH
Then reload your shell:
source ~/.bashrc
4. Verify Installation
mvn -version
You should see:
Apache Maven 3.9.11
Java version: 17.x.x

🧪 Optional: Use SDKMAN for Version Switching
If you want flexibility to switch Maven versions:
curl -s "https://get.sdkman.io/" | bash
source "$HOME/.sdkman/bin/sdkman-init.sh"
sdk install maven

🔧 Troubleshooting Tips
	• Make sure Java 17 is installed and JAVA_HOME is set.
	• If mvn isn’t recognized, double-check your PATH and M2_HOME settings.
	• You can also symlink Maven for global access: 
sudo ln -s /opt/maven/bin/mvn /usr/bin/mvn

Sources: [Apache Maven Install Guide](https://maven.apache.org/install.html), [DigitalOcean Tutorial](https://www.digitalocean.com/community/tutorials/install-maven-linux-ubuntu)