# Flask App Deployment on AWS EKS with RDS MySQL

## Project Overview :
  
In this project, I have demonstrated the deployment of a Flask web application on AWS EKS (Kubernetes).The application is connected to a MySQL database hosted on AWS RDS. The deployment includes containerization, Kubernetes manfiests, and service exposure using a LoadBalancer.

This project helped me understand real-world cloud infrastructure, database connectivity and debugging issues in a Kubernetes enviorment.

## Tech Stack :

  - Docker
  - AWS EKS (Kubernetes)
  - AWS RDS (MySQL)
  - AWS ECR
  - Kubectl
  - Eksctl
  - Flask
  - Kubernetes YAML manifests


## Architecture :

User → AWS LoadBalancer → Kubernetes (EKS Cluster) → Flask Application → AWS RDS (MySQL)

## Architecture Explanation :

- The user sends a request through the browser.
- The request hits the AWS LoadBalancer service created in Kubernetes.
- The LoadBalancer routes traffic to the Flask application running inside the EKS cluster.
- The Flask application processes the request and interacts with the AWS RDS MySQL database.
- The response is sent back to the user.

## Workflow (Refer to screenshots) :

1. I had a Flask-based web application.
2. Created a Dockerfile to containerize the application.
3. Built the Docker image and pushed it to AWS ECR.
4. Set up an AWS EKS cluster.
5. Configured Kubernetes manifests for deployment and service.
6. Deployed the application to the EKS cluster.
7. Connected the application to AWS RDS MySQL database.
8. Exposed the application using a LoadBalancer service.
9. Verified end-to-end connectivity and functionality.

## Challenges & Learnings :

- Understood how Kubernetes services expose applications externally.
- Learned how to connect an application running inside EKS to an external RDS database.
- Faced issues with networking and resolved connectivity between pods and database.
- Gained hands-on experience with Docker image building and pushing.
- Improved understanding of cloud architecture and real-world deployment flow.

## Limitations :

- Deployment is manual (no CI/CD pipeline implemented).
- Default VPC is used instead of a custom VPC setup.
- No auto-scaling configured for the application.
- No monitoring or logging system integrated.
- Basic security setup without secrets management.

## Future Improvements :

- Implement CI/CD pipeline using GitHub Actions.
- Use Kubernetes Secrets for secure credential management.
- Add Ingress controller for better routing instead of LoadBalancer.
- Configure Horizontal Pod Autoscaler (HPA) for scalability.
- Integrate monitoring tools like Prometheus and Grafana.
- Deploy infrastructure using Terraform (Infrastructure as Code).



### Note : Application source code is open source. All infrastructure, containerization, and deployment work is done by me.

## Screenshots :

Database creation on AWS RDS -

![alt text](screenshots/rds.png)
    
       
  
 


EKS Cluster creation on AWS -

![alt text](screenshots/cluster.png)



       



Running pods and service -

![alt text](screenshots/terminal.png)


App live and accessed on browser -

![alt text](screenshots/app_live.png)



