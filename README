# Node.js Application Deployment with Docker, AWS & CI/CD

A hands-on DevOps project demonstrating the containerization, continuous integration, continuous deployment, and cloud monitoring of a Node.js application using Docker, GitHub Actions, and AWS services.

The application is deployed on an AWS EC2 instance, with Amazon ECR for Docker image storage and Amazon CloudWatch and SNS for infrastructure monitoring and email notifications.

## 🚀 Live Application

**Application URL:** [http://13.60.157.138/](http://13.60.157.138/)

The Node.js application is successfully deployed and running on AWS EC2.

## 🛠️ Technologies & Tools

- **Node.js** – Backend application development.
- **Docker** – Application containerization.
- **Docker Compose** – Container management.
- **Git & GitHub** – Source code management.
- **GitHub Actions** – CI/CD automation.
- **AWS ECR** – Docker image storage.
- **AWS EC2** – Application hosting.
- **AWS IAM** – Identity and access management.
- **Linux / Ubuntu** – EC2 server environment.
- **SSH** – Secure remote server access.
- **Amazon CloudWatch** – Infrastructure monitoring and alarms.
- **Amazon SNS** – Email notifications.

## ⚙️ Project Implementation

### 1. Containerize Node.js Application

- Created a Dockerfile to define the Node.js application environment.
- Used the Node.js Alpine image as the base image.
- Configured the working directory and application dependencies.
- Built and ran the application using Docker.
- Created a Docker Compose configuration for container management.

### 2. Set Up GitHub Actions CI/CD Pipeline

- Created a GitHub Actions workflow inside `.github/workflows/`.
- Configured automatic workflow execution on pushes to the `main` branch.
- Integrated AWS authentication into the GitHub Actions workflow.
- Automated Docker image building and pushing to AWS ECR.

### 3. Push Docker Images to AWS ECR

- Created an AWS Elastic Container Registry (ECR) repository.
- Configured IAM credentials for GitHub Actions.
- Stored AWS credentials and configuration securely using GitHub repository secrets.
- Integrated Amazon ECR authentication into the pipeline.
- Automated Docker image uploads to ECR.

### 4. Deploy Node.js Application on AWS EC2

- Created and configured an Ubuntu EC2 instance.
- Installed Docker and Docker Compose.
- Configured EC2 IAM permissions to access AWS ECR.
- Configured SSH access for remote deployment.
- Automated deployment through GitHub Actions.
- Pulled Docker images from ECR and ran the application container on EC2.

### 5. Configure Amazon CloudWatch Monitoring

- Created a CloudWatch alarm to monitor EC2 CPU utilization.
- Configured the alarm threshold to trigger when average CPU utilization exceeds 80%.
- Set the monitoring period to 5 minutes.
- Verified that CloudWatch successfully receives EC2 metrics.
- Configured alarm actions to enable notifications through SNS.

### 6. Configure Amazon SNS Email Notifications

- Created an SNS topic named `nodejs-ec2-alerts`.
- Configured an email subscription.
- Confirmed the email subscription.
- Connected the SNS topic to the CloudWatch alarm.
- Published a test message to verify email notification delivery.

## 🔄 CI/CD Workflow

The project follows this deployment process:

1. Developer pushes code changes to GitHub.
2. GitHub Actions automatically triggers the CI/CD workflow.
3. Docker image is built.
4. GitHub Actions authenticates with AWS.
5. Docker image is pushed to Amazon ECR.
6. GitHub Actions connects to EC2 through SSH.
7. EC2 pulls the latest Docker image from ECR.
8. Docker Compose recreates the application container.
9. The updated Node.js application runs on EC2.

## 📊 Monitoring & Alerting Architecture

CloudWatch and SNS provide an additional monitoring layer for the deployed infrastructure.

**Monitoring configuration:**

| Configuration | Value |
|---|---|
| Monitoring service | Amazon CloudWatch |
| Monitored resource | AWS EC2 |
| Metric | CPUUtilization |
| Alarm name | NodeJS-EC2-High-CPU |
| Threshold | Greater than 80% |
| Evaluation period | 5 minutes |
| Notification service | Amazon SNS |
| SNS topic | nodejs-ec2-alerts |
| Notification method | Email |

**Monitoring workflow:**

1. CloudWatch collects EC2 CPU utilization metrics.
2. CloudWatch evaluates the configured alarm threshold.
3. When the threshold is breached, the alarm enters the ALARM state.
4. The alarm triggers its configured SNS notification action.
5. SNS sends an email notification to the subscribed address.

## 📌 Project Status

**Successfully Deployed**

- Node.js application containerized using Docker.
- GitHub Actions CI/CD pipeline configured.
- Docker images successfully pushed to AWS ECR.
- Application deployed and running on AWS EC2.
- CloudWatch CPU utilization alarm configured.
- SNS email subscription confirmed.
- SNS email delivery successfully tested.

## 🎯 What I Learned

Through this project, I gained practical experience with:

- Docker containerization and Docker Compose.
- CI/CD automation using GitHub Actions.
- AWS ECR and EC2 integration.
- AWS IAM roles and permissions.
- Secure SSH-based deployment.
- Infrastructure monitoring using Amazon CloudWatch.
- Creating CloudWatch metric alarms.
- Email notifications using Amazon SNS.
- Understanding the relationship between monitoring, alarms, and notifications.

---

**Project Focus:** Building and deploying a containerized Node.js application with automated CI/CD, AWS infrastructure monitoring, and email alerting.
