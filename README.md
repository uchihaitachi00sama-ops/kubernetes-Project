# Web App on Docker + Kubernetes

A simple static web page served by `nginx:alpine`, packaged as a Docker image, pushed to Docker Hub, and deployed on Kubernetes with 3 replicas.

## Project structure
```
.
├── app/                 # web application files
│   ├── index.html
│   └── style.css
├── k8s/
│   └── deployment.yaml  # Deployment with 3 replicas
├── Dockerfile
└── .dockerignore
```

## Docker Hub image
https://hub.docker.com/r/YOUR_DOCKERHUB_USERNAME/web-app

## 1. Build the image
```bash
docker build -t YOUR_DOCKERHUB_USERNAME/web-app:1.0 .
```

## 2. Run it locally to verify
```bash
docker run -d -p 8080:80 --name web-test YOUR_DOCKERHUB_USERNAME/web-app:1.0
```
Open http://localhost:8080. Clean up with `docker rm -f web-test`.

## 3. Push to Docker Hub
```bash
docker login
docker push YOUR_DOCKERHUB_USERNAME/web-app:1.0
```

## 4. Deploy on Kubernetes (Minikube)
```bash
minikube start --driver=docker
kubectl apply -f k8s/deployment.yaml
kubectl get deployments
kubectl get pods
```
Expected: 3 pods in `Running` state.

## 5. (Optional) View a pod in the browser
```bash
kubectl port-forward deployment/web-deployment 8081:80
```
Open http://localhost:8081 (press Ctrl+C to stop).

## Cleanup
```bash
kubectl delete -f k8s/
minikube stop
```

## Team
- Name 1
- Name 2
