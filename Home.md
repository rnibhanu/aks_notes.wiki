Azure Kubernetes Service:

AKS is Microsoft Azure’s managed Kubernetes solution that lets you run and manage containerized applications in the cloud. Since this is a managed Kubernetes service, Microsoft takes care of a lot of things for us such as security, maintenance, scalability, and monitoring. This makes us quickly deploy our applications into the Kubernetes cluster without worrying about the underlying details of building it.
In this post, we will see how we can build the Kubernetes cluster on Azure AKS, Accessing clusters from outside, configuring kubectl to work with AKS cluster, and many more.
* Prerequisites
* Install Azure CLI and Configure
* Creating AKS Cluster
* Configure Kuebctl With AKS Cluster
* Example Project
* Create a Deployment and Access it
* Kubernetes Dashboard
* Delete the Cluster
* Summary
* Conclusion

Prerequisites

The prerequisites to this post are Docker essentials and Kubernests essentials. We are not going to discuss the basics such as what is a container or what is Kubernetes, rather, we will see how to build a Kubernetes cluster on Azure AKS. Below are the prerequisites you should know before going through this article

Docker Essentials

You need to understand Docker concepts such as creating images, container management, etc. Below are some of the links that you can understand about Docker if you are new.
* Docker Docs
* Docker — A Beginner’s guide to Dockerfile with a sample project
* Docker — Image creation and Management
* Docker — Container Management With Examples
* Understanding Docker Volumes with an example