## Continuous Deployment.

server4(K8 control plane)
K8 master
ArgoCD 

Server5(K8 Agent)
K8 agent components
Docker

**server4(K8 control plane) **
K8 master
ArgoCD
Docker

The control plane and ArgoCD is installed on the same server. 

sudo apt update
sudo apt install -y docker.io
sudo systemctl start docker
sudo systemctl enable docker

sudo apt update
sudo apt install -y apt-transport-https curl
curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -
echo "deb https://apt.kubernetes.io/ kubernetes-xenial main" | sudo tee /etc/apt/sources.list.d/kubernetes.list
sudo apt update
sudo apt install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl

sudo kubeadm init

You get the command to make your Nodes join after the init command. (The shown command must be run as a root on agent server)

**ArgoCD installation**
1 - The ArgoCD is installed on the server using a YAML file, using `kubectl appy -f <filename>`
2 - change ArgoCD from clusterIP to NodePort svc type `kubectl patch svc <name of the server that its installed on> -n <name of the namespace> -p {"spec":("type":"NodePort")}`

3 - fetch the password - <command>

Optional Enable TLS with Ingress

```
helm repo add jetstack https://charts.jetstack.io
helm repo update
helm install\
cert-manager jetstack/cert-manager\
--namespace cert-manager\
--create-namespace \
--version v1.11.0 \
--set installCRs=true
```

Once the cert-manager is installed, we need to create a cert - issuer(lets Encrypt). we can do so by using a editing letsencrypt-product.yaml file.
add the below content:

<apiversion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
    name: Letsencrypt-prod
spec:
    acme:
        server: https://acme-v02.api.Letsencrypt.org/directory
        email: deepakr@gmail.com
        privteKeySecretref:
            name: Letsencrypt-prod
        solver:
         - http01:
            ingress:
                class: nginx>

kubectl apply -f letsencrypt-product.yaml

4 - Create an ingress to expose the ArgoDC using the ingress file from the official site of the Argo CD
<ingress.yaml>.
apply the nginx-ingress controller using the command - <command>

Once the ingress is up, we should be able to access it over https and using Domain name.

The login password for the ArgoDc can be fetched using kubectl command.


#NOTE: The K8 cluster needs to be created and the agents needs to be added to that cluster. create cluster commands are run even on the agent server.

**Server5(K8 Agent)**
`sudo apt update`
`sudo apt upgrade`
<Create K8 cluster command from the official documentations>
1-download the needed dependencies.
2- `mkdir .kube`
3- `cd .kube`
4- `cp /etc/<yaml of the cluster of K8> ./config`
5- change the ownership of the config file to the user. `sudo chown user:group config`
6- `chmod 600 config`
7- `export KUBECONFIG=~/.kube/config`

**Once the ArgoCD is sucessfully set-up, we can now add the Agent node from the ArgoCD UI.**
To do so, we need to copy the kubeconfig and use that context to register to ArgoCD

1 - on the Agent node, `cat config` , copy the content of this file and create a new config file on the ArgoCD server.
example create a file called app-config.yaml and paste the copied content here. (make sure to update the IP address in the Config file to server IP of the Agent node)

2 - export the new config using `export KUBECONFIG=~/.kube/app-config.yaml` (this will enable the control plane to talk to Agent node)

3 - install the ArgoCD CLI tool, this will enable us to fire the command that will register the node to the control plane.
    a)login into the ArgoCD from the CLI 
    #NOTE: we need to be aware of the context we are present in. the credentials for argoCD is present in default "config", therefore we need to use the 
     export command to switch back to it to fetch it. 
    if we want to run command on the agent server, we need to switch the context again from confif-->app-config.yaml using the export command
   
    b) `argocd cluster add <context, "default" in this case> --name <name of the cluster we want to use>`  [context is using - app-config.yaml]

**Registration of the agent node can be post successful login.**

#Deployment and Service YAML file.

create deplyment and svc file. apply using kubectl on the control-plane.

**We can create the Application (service and its underlying pods using deployment file) on the UI of the ArgoCD or create Manifest file and create this from the CLI**

Prune - Helps delete any resource created manually 
Self Heal - Helps sync the actual state and desired state by bringing up resource if deleted accidently or done by machine. 

Select the designation to create the resource as "Agent-node" in the UI.


##Trigger the CD job after the CI Automatically 

This integration can be done on the UI as well.

To achieve this as a **stage** in the Jenkins File, we can add another stage- We will be using the API of the jenkins.
We must specify some of the headers when using the API

we will be passing in a token as parameter that we will be getting from Jenkins 3rd pipeline that will integrate CI and CD. This needs to be included in the Jenkins URL that we mention in the Stage(Tigger CD Pipeline)

On the Jekins UI, create another Pipeline. configure it and select the "This Project is parameterized" > select add a string parameter> mention the name of the name of the token = IMAGE_TAG. This generated token is passed as Gitop-token in the URL that is used in stage to trigger the CD pipeline. 

#To create the API, click username on the Top right of the screen>configure> name the token as JENKINS_API_TOKEN> click Generate.

This newly created token is added in the credential section which will be used by the 1st pipeline to trigger the second one.

This Pipeline will need another Git-repo that has the Deployment and svc yaml file and the new Jenkins file[CI-CD] (This is what the ArgoCD will watch to get the desired state)


#Edit the image name in the deployment.yaml with the new Tag for every build.
We can achieve this by adding stage in the CI-CD Jenkins file. 




