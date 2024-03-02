Welcome to the End-to-End-CICD wiki!

**List of Tools:**
* Git
* Jenkins (Master and Slave)
* Docker, DockerHub
* Maven Basics
* SonarQube
* Kubernetes
* ArgoCD

**NOTE:When you install a tool, it by default creates a User on that machine. These users can be added to different groups so that they can inherit their access. Need to define the useradd to the groups for access using chmod**

Server1(Jenkins Master)
Jenkins
Maven and Java plugins


Server2(Jeknins Agent 1)
maven - Packaging and and testing
Docker

Server3(Jenkins Agent 2)
SonarQube
java

server4(K8 control plane)
K8 master
ArgoCD 

Server5(K8 Agent)
K8 agent components
Docker


**Server1(Jenkins-UI)**
**NOTE: Any tools that we will be installing on worker Nodes, the corresponding plugins must be installed in Jekins via the UI.**
1- sudo apt update
2- sudo apt upgrade 

sudo apt install openjdk-11-jdk -y

sudo wget -O /usr/share/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key
echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null
sudo apt-get update
sudo apt-get install jenkins -y

confirm if Jenkins is running.
![image](https://github.com/KingZeus0108/end-to-end-CICD/assets/105196020/b0995398-e45a-4bfd-be4c-bde47b72ca6f)

We can disable the hogging up of resource on our master by making the number of executors to 0 in the built-in node from the Jenkins UI.
![image](https://github.com/KingZeus0108/end-to-end-CICD/assets/105196020/8adaf8a7-f8b0-4894-a6ab-443b75c63689)


**Server2(Jenkins Agent 1)**
install Jenkins-agent and Java JDK.
we will need to create another user called Jenkins(`sudo adduser jenkins`), we want to run Jenkins as a specific user and not as root user.
provide machine-root access to user Jenkins (`sudo usermod -aG root jenkins`)
We will need to install docker on the agent as this will be creating the image and push to DockerHub.
To be able to create a images, the Jenkins user on this machine will need to run docker commands, there we will need to add the Jekins user to docker group using --> `sudo usermod -aG docker jenkins`

# Create a Remote SSH connection between the Jenkins controller and its Agent
1 - from the master/controller server, SSH into the agent server (This provides the necessary permission to the user from the master to agent server)
`ssh username@Agent_IP`
create the rsa key-pair using the command ssh-keygen.(make sure the ~/.ssh folder is present, create if not)
copy this rsa_pub of the agent and paste it in the master ~/.ssh/authorized_keys file.

we can also create the connection from jenkins UI by copying and pasting the given command on to the agent from the controller.
2 - The Agent setup needs to be also made from the UI. We need to provide the rsa_pub key in the UI, in the credentials section.

# Reverse Proxy using Nginx
Install nginx on the server that you want to create the reverse proxy on. 
run the below commands:
`sudo apt update`
`sudo apt install nginx`

in order for the nginx to serve the content, its necessary to create a server block with correct directives:
create a file --> `sudo vi /etc/nginx/sites-available/<file having name of the DNS that you want>`

Paste the below block(this is similar to the default, except with latest changes)

```
upstream jenkins{
   server <full IP of the server we want the DNS to be created for>
}

server {
    listen 80;
    server_name www.example.com example.com;
    location /app {
        proxy_pass http://127.0.0.1:8080;
    }
}

location /examples {
    proxy_pass http://localhost:8080/examples;
    proxy_buffering off;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-Host $host;
    proxy_set_header X-Forwarded-Port $server_port;
}
```

Create a symlink which the nginx reads during the startup (from dir sites-available to sites-enabled)
`sudo ln -s /etc/nginx/sites-available/<file having name of the DNS that you want> /etc/nginx/sites-enabled`

test the config using --> `sudo nginx -t`
restart --> `sudo systemctl restart nginx`

# Add certificate (with TLS) using certbot

install certbot --> `sudo apt install certbot python3-certbot-nginx`

to create certificate, use the command: `sudo certbot --nginx -d <domain name>`


## Actions and plugins on server1(Jenkins Master, post the master-agent setup)

1 - we need to install maven on the same server as that of the Jenkins UI one, from Manage jenkins> Available Plugins.(search for pipeline maven integration, maven integration)
2 - Even Java plugins is needed (search for adapotium> eclipse temurin installer)

**NOTE: the installed plugin needs to be configured to pick up the version of maven and Java when downloading on the server.** Done in Global tools configuration settings. The names mentioned in the global settings is to be used in the Jenkins file>label section.

3 - **Git - credential setup** - We can create a git token of the main branch of the project and save this in the credentials section in the Jenkins UI. This credential is used as "credentialsId" in Jenkins file.

4 - configure the pipeline to pick up the Jenkins file from the git repo using the git token from the UI.

5 - commit the changes of Jenkins files to trigger the pipeline.

# Setting up of SonarQube

Server3(Jenkins Agent 2)
1- create Postgres repository
2- install Postgres
3- Create Database Repo for SonarQube
4- install java

SonarQube needs Linux kernel Tuning to function properly, We can do this by editing the below files.
1 - sudo vim /etc/security/limits.conf
    add --> sonarqube - nofile 65536
    add --> sonarqube - noproc 4096

2 - Increase Mapped memory Regions
    sudo vim /etc/sysctl.conf
    add --> vm.max_map_count = 262144

**NOTE: Reboot the system, so that the above config can take effect**

Post above steps, we can download and install SonarQube

**visit SonarQube install video**

Once the SonarQube is set up, we need to integrate it with Jenkins. that way jenkins will send the package for static analysis. 

1- Create a token from the SonarQube UI(My account> Security>Generate Token)

we can also create a reverse proxy using nginx, same as we did for jenkins server.

2- add the above created Token in credentials in jenkins UI.(dashnboard> manage Jenkins> credentials)

3 - We need to install the sonar appropriate plugins(SonarQube scanner, Sonar Quality gate) in jenkins UI, that will use the above creds to function.

Add the sonar analysis block in the Jenkins file.

4- Configure the SonarQube server in the Jenkins UI(dashboard> manage Jenkins> configure systems> sonarQube scanner) - this step is to specify which server the sonar is situated in.

5- Configure the SonarQube to install the scanner in the Jenkins UI(dashboard> manage Jenkins> FGlobal tool configuration> sonarQube scanner)

6 - introduce a Quality gate --> This step enables us to block the deployment if the Quality fails. In order for us to achieve this, we need feedback from SonarQube about the quality result. for this we need to use a webhook from SonarQube.

On SonarQube UI(Administration>Configuration>webhooks>Create)

Add another stage in Jenkins file with Quality gate.  

#Creating Docker image and pushing to DockerHub

1- install the Docker Plugins in the Jenkins UI. 
![image](https://github.com/KingZeus0108/end-to-end-CICD/assets/105196020/f463a566-2054-4ab7-bd0a-e1b92c4ea17e)

Create env variables block in the Jenkins file that will be used when creating the containers.

2- setup the Dockerhub credential which the Jenkins will use for authenticating Docker Hub. (Dashboard>Manage Jenkins> credentials> system> global credentials)

3 - Once the above setup is completed, we can go ahead and add the docker stage in the Jenkins file.

4 - Create a Docker file in the root of the source code.

test is the CI is working as expected. 