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

The control plane and ArgoCD is installed on the same server. 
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