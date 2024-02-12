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

Server3(Jeknins Agent 2)
SonarQube
SonarQube needs Linux kernel Tuning to function properly, We can do this by editing the below files.
1 - sudo vim /etc/security/limits.conf
    add --> sonarqube - nofile 65536
    add --> sonarqube - noproc 4096
2 - Increase Mapped memory Regions
    sudo vim /etc/sysctl.conf
    add --> vm.max_map_count = 262144

**NOTE: Reboot the system,so that the above config can take effect**

server4(K8 control plane)
K8 master
ArgoCD 

Server5(K8 Agent)
K8 agent components
Docker


**Server1(Jenkins Master)**
**NOTE: Any tools that we will be installing on worker Nodes, the corresponding plugins must be installed in Jekins via the UI.**
1- sudo apt update
2- sudo apt upgrade 

install Java commands.
<>

install Jenkins commands.
<>

confirm if Jenkins is running.
We can disable the hogging up of resource on our master by making the number of executors to 0 in the built-in node from the Jenkins UI.
![image](https://github.com/KingZeus0108/end-to-end-CICD/assets/105196020/8adaf8a7-f8b0-4894-a6ab-443b75c63689)

we need to install maven on the same server as that of the Jenkins UI one, from Manage jenkins> Available Plugins.(search for pipeloine maven integration, maven integration)
Even Java plugins is needed(search for adapotium> eclispe temurin installer)

**Server2(Jenkins Agent 1)**
install Jenkins-agent and Java JDK.
we will need to create another user called Jenkins(`sudo adduser jenkins`), we want to run Jenkins as a specific user and not as root user.
provide machine root access to user Jenkins (`sudo usermod -aG root jenkins`)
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


## Writing Jenkins file.
```
pipeline {
    agent any // This specifies that the pipeline can run on any available agent
    
    environment {
        // Define environment variables here
        JAVA_HOME = '/usr/lib/jvm/java-11-openjdk-amd64'
        MAVEN_HOME = '/usr/share/maven'
        PATH = "$MAVEN_HOME/bin:$PATH"
    }
    
    tools {
        // Define tools to be used in the pipeline
        maven 'Maven 3.8.3' // This refers to the Maven installation configured in Jenkins
        jdk 'Java 11' // This refers to the Java JDK installation configured in Jenkins
    }

    stages {
          stage ('Clean workspace') {
            steps {
                cleanWs
            }
        }
        stage('Build') {
            steps {
                // Here you can define the steps of your build process
                echo 'Building...'
                sh 'mvn clean install' // Example Maven build command
            }
        }
        stage('Test') {
            steps {
                // Test stage
                echo 'Testing...'
                sh 'mvn test' // Example Maven test command
            }
        }
        stage('Deploy') {
            steps {
                // Deployment stage
                echo 'Deploying...'
                sh 'mvn deploy' // Example Maven deploy command
            }
        }
    }
}

```
