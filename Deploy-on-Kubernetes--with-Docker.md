
https://docs.docker.com/docker-for-windows/edge-release-notes/

Kubernetes is only available in Docker for Windows 18.02 CE Edge. Kubernetes support is not included in Docker for Windows 18.02 CE Stable. To find out more about Stable and Edge channels and how to switch between them, see General configuration.

Docker for Windows 18.02 CE Edge includes a standalone Kubernetes server and client, as well as Docker CLI integration. The Kubernetes server runs locally within your Docker instance, is not configurable, and is a single-node cluster.

The Kubernetes server runs within a Docker container on your local system, and is only for local testing. When Kubernetes support is enabled, you can deploy your workloads, in parallel, on Kubernetes, Swarm, and as standalone containers. Enabling or disabling the Kubernetes server does not affect your other workloads.

kubectl version

kubectl cluster-info

kubectl get nodes

kubectl create -f https://raw.githubusercontent.com/kubernetes/dashboard/master/src/deploy/recommended/kubernetes-dashboard.yaml

kubectl get pods — namespace=kube-system

kubectl port-forward kubernetes-dashboard-`7798c48646-ctrtl` 8443:8443 — namespace=kube-system

kubectl run hello-nginx --image=nginx --port=80

kubectl get pods

kubectl describe pod hello-nginx-5d47cdc4b7-wxf9b

kubectl get deployments

kubectl describe service hello-nginx

kubectl scale --replicas=3 deployment/hello-nginx

kubectl get deployment


