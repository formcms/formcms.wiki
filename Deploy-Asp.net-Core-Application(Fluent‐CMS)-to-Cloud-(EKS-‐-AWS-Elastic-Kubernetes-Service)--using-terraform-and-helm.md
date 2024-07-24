With so many tool, terraform, helm, now day, it is not that difficult for a developer with network/computer science knowledge to deploy you applications to cloud, after all, developer have advantage for code as infrastructure.   

# Debug/Test your code/config in local environment

## Prerequisites

Cloud is not free, and operations on cloud is slow, so test your code and config in local environment save both money and time. I am using Kind, here is the list
- kind: kind is a tool for running local Kubernetes clusters using Docker container “nodes”.
- helm: Helm is the package manager for Kubernetes
- terraform: Terraform is an infrastructure as code tool that lets you build, change, and version infrastructure safely and efficiently.
- kubectl: Kubernetes provides a command line tool for communicating with a Kubernetes cluster's control plane, using the Kubernetes API.

## Install 
1. create a cluster
   ```shell
   kind create cluster --name cms     
   ```
2. create resource
   cd `fluent-cms/k8_deploy/kind`
   ```shell
   terraform apply
   ```
3. test installation
   ```shell
   kubectl get service   #check if cms-app-aspnet-core exists
   kubectl port-forward svc/cms-app-aspnet-core 8080:80 &
   ```
   Then use a browser navigate to `http://localhost:8080`, see if everything works.
4. check the app log
   ```shell
   kubectl get pod  # find the pod whose name starts with cms-app
   kubectl logs cms-app-aspnet-core-6976f7b57f-rttwp -f
   ```

# Deploy to EKS
