 Welcome to the rancher wiki! 

#  rancher:Open source container management platform:

Rancher is a complete container management platform that simplifies deploying and managing containers at scale with Kubernetes. It provides a powerful way to manage multi-cluster Kubernetes environments with ease, enabling developers and operators to deploy, monitor, and scale containerized applications.

# key features of rancher:
### Multi-Cluster Management:
 Rancher lets you manage and scale multiple Kubernetes clusters across on-premise data centers and public cloud providers (e.g., AWS, GCP, Azure).

### Unified Management:
 Easily manage workloads and services across clusters, whether they are hosted on a cloud provider or on-premise.

### Self-Service for Developers: 
Rancher’s user interface is designed to give developers the tools they need to deploy applications with Kubernetes while abstracting away much of the complexity of Kubernetes

### Role-Based Access Control (RBAC):
Manage user permissions and access to different Kubernetes resources based on their roles.

### Application Management with Helm: 
Use Helm charts to deploy applications to Kubernetes clusters with ease, simplifying complex deployment processes.

### Integrated Monitoring and Logging:
 Built-in monitoring and logging solutions that allow you to keep track of the health and performance of your clusters and applications.


### Kubernetes as a Service: 
Rancher can provision Kubernetes clusters on-demand, making it easy for developers to quickly spin up a new cluster for development, testing, or production environments. 


# quick start
### 1. Get Started with Rancher
To get started with Rancher, follow these installation steps:
### For Docker:
The simplest way to run Rancher locally is using Docker. Run the following command to start Rancher on your machine:
docker run -d --restart=unless-stopped -p 80:80 -p 443:443 rancher/rancher:latest
### For Kubernetes:
Deploy Rancher to your existing Kubernetes cluster using Helm:

Add the Rancher Helm repository:
helm repo add rancher-stable https://releases.rancher.com/server-charts/stable
helm repo update

Install Rancher:
helm install rancher rancher-stable/rancher --namespace cattle-system --set hostname=rancher.my.org

Access Rancher by going to https://rancher.my.org.

for more information visit https://ranchermanager.docs.rancher.com/getting-started/installation-and-upgrade
