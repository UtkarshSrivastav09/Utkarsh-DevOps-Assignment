# README: Flask & MongoDB Kubernetes Deployment

## Overview
This project demonstrates the deployment of a **Python Flask application** connected to **MongoDB** on a Kubernetes cluster with:

- Multiple replicas of the Flask app  
- MongoDB with authentication  
- Persistent storage  
- Horizontal Pod Autoscaling (HPA)  
- Proper resource management  

---

## Autoscaling Setup & Results

- **HPA Configuration**:  
  - Target: Flask Deployment  
  - Min Replicas: 2  
  - Max Replicas: 5  
  - CPU Utilization Threshold: 70%  

- **Testing Method**:  
  - Simulated high CPU load on Flask pods using load generators.  
  - Monitored pod scaling using `kubectl get hpa` and `kubectl get pods`.

- **Results**:  
  - Pods scaled from 2 → 4 under high load.  
  - Scaling occurred automatically and maintained application availability.  

**Screenshots of Autoscaling Results:**  
![Autoscaling Result 1](screenshots/autoscaling-1.png)  
![Autoscaling Result 2](screenshots/autoscaling-2.png)  


## How to View the Application

- Flask app URL (via NodePort or port-forwarding): `http://<minikube-ip>:<node-port>`  
- `/` endpoint: Displays current time  
- `/data` endpoint: Supports POST (insert data) and GET (retrieve data)  


