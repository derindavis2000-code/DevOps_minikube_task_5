\# Kubernetes Cluster with Minikube (Task 5)



\## Objective

Build a local Kubernetes cluster using Minikube and deploy an application.



\## Tools Used

\- Docker Desktop

\- Minikube

\- kubectl

\- Git Bash



\## Steps Performed



1\. Installed Docker, kubectl, and Minikube.

2\. Started Kubernetes cluster using:

&nbsp;  minikube start --driver=docker

3\. Created a Deployment (nginx) with 2 replicas.

4\. Exposed the application using NodePort Service.

5\. Accessed application in browser.

6\. Scaled deployment to 4 replicas.

7\. Verified using kubectl commands.

8\. Checked logs and described deployment.



\## Kubernetes Concepts Used

\- Pods

\- Deployment

\- Service (NodePort)

\- Scaling

\- Logs \& Describe



\## Commands Used



kubectl apply -f deployment.yaml  

kubectl apply -f service.yaml  

kubectl get pods  

kubectl get services  

kubectl scale deployment nginx-deployment --replicas=4  

kubectl describe deployment nginx-deployment  

kubectl logs <pod-name>



\## Outcome



Successfully deployed and managed a containerized application in a local Kubernetes cluster using Minikube.

