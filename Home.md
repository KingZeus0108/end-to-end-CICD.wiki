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

**Server1(Jenkins Master)** 
Jenkins
Docker

**Server2(Jeknins Agent 1)**
maven - Packaging and and testing


**Server3(Jeknins Agent 2)**
SonarQube
SonarQube needs Linux kernel Tuning to function properly, We can do this by editing the below files.
1 - sudo vim /etc/security/limits.conf
    add --> sonarqube - nofile 65536
    add --> sonarqube - noproc 4096
2 - Increase Mapped memory Regions
    sudo vim /etc/sysctl.conf
    add --> vm.max_map_count = 262144

**NOTE: Reboot the system,so that the above config can take effect**

**server4(K8 control plane)**
K8 master
ArgoCD 

**Server5(K8 Agent)**
K8 agent components
Docker


Server1(Jenkins Master)
**NOTE: Any tools that we will be installing on worker Nodes, the corresponding plugins must be installed in Jekins via the UI.**
1- sudo apt update
2- sudo apt upgrade 

install Java commands.
<>

install jenkins commands.
<>

confirm if jenkins is running.

