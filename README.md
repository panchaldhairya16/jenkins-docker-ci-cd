# jenkins-docker-ci-cd
Jenkins Deployment on AWS EC2 including Jenkins CI/CD Pipeline (GitHub → Jenkins →  Docker → Nginx)


# Jenkins CI/CD Pipeline on AWS EC2 using Docker and Nginx

## 🚀 Project Overview

This project demonstrates an automated CI/CD pipeline using **Jenkins, GitHub, Docker, Docker Hub, Nginx, and AWS EC2**.

The objective is to automate website deployment whenever a developer pushes new code to a GitHub repository.

Jenkins automatically fetches the latest source code, builds a Docker image, pushes it to Docker Hub, and deploys the updated website on an AWS EC2 Ubuntu server.

## 🏗️ Architecture

```text
       Developer
           |
           | Git Push
           v
      GitHub Repository
           |
           | GitHub Webhook
           v
     Jenkins on AWS EC2
           |
           | Checkout Source Code
           v
      Build Docker Image
           |
           | Push Image
           v
        Docker Hub
           |
           | Pull Image
           v
      Docker Container
           |
           v
          Nginx
           |
           v
     Website Live on EC2
```

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| AWS EC2 | Cloud server for Jenkins and website deployment |
| Ubuntu 24.04 | Operating system |
| Jenkins | CI/CD automation |
| Git & GitHub | Source code management |
| GitHub Webhook | Automatic pipeline triggering |
| Docker | Containerization |
| Docker Hub | Docker image registry |
| Nginx | Web server |
| Java 21 | Jenkins runtime |

## 📁 Project Structure

```text
jenkins-docker-cicd/
│
├── index.html
├── Dockerfile
└── Jenkinsfile
```

## ⚙️ Step 1: Launch AWS EC2 Instance

Create an EC2 instance with the following configuration:

- AMI: Ubuntu Server 24.04 LTS
- Instance Type: t2.medium or equivalent
- Storage: 20–30 GB
- Security Group:

| Type | Port | Purpose |
|---|---|---|
| SSH | 22 | Server access |
| HTTP | 80 | Website access |
| Custom TCP | 8080 | Jenkins dashboard |

Restrict SSH and Jenkins access to trusted IP addresses.

## ⚙️ Step 2: Install Java and Jenkins

Update Ubuntu:

```bash
sudo apt update
sudo apt upgrade -y
```

Install Java 21:

```bash
sudo apt install fontconfig openjdk-21-jre -y
```

Verify Java:

```bash
java -version
```

Install Jenkins LTS using the official Jenkins Debian repository:

```bash
sudo mkdir -p /etc/apt/keyrings

sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key

echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc]" \
https://pkg.jenkins.io/debian-stable binary/ | \
sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null

sudo apt update

sudo apt install jenkins -y
```

Start Jenkins:

```bash
sudo systemctl enable jenkins
sudo systemctl start jenkins
```

Check status:

```bash
sudo systemctl status jenkins
```

Access Jenkins:

```text
http://EC2_PUBLIC_IP:8080
```

Get the initial administrator password:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Complete the Jenkins initial setup wizard.

## ⚙️ Step 3: Install Docker

Install Docker Engine using the official Docker Ubuntu repository.

Verify installation:

```bash
sudo docker --version
sudo docker run hello-world
```

Start Docker:

```bash
sudo systemctl enable docker
sudo systemctl start docker
```

Give Jenkins permission to access Docker:

```bash
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
```

Verify:

```bash
sudo -u jenkins docker ps
```

**Note:** Docker group membership grants root-equivalent privileges. This configuration is intended for a controlled learning environment.

## 🌐 Step 4: Create Website

Create `index.html`:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Jenkins CI/CD Project</title>
</head>
<body>
    <h1>Welcome to Jenkins CI/CD Pipeline!</h1>
    <h2>Deployed using Docker and Nginx</h2>
    <p>GitHub → Jenkins → Docker → Nginx</p>
</body>
</html>
```

## 🐳 Step 5: Create Dockerfile

Create a file named `Dockerfile`:

```dockerfile
FROM nginx:alpine

COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80
```

This Dockerfile uses the lightweight Nginx Alpine image and copies the website into the Nginx default document root.

## 🔐 Step 6: Configure Docker Hub

1. Create a Docker Hub account.
2. Create a repository named `jenkins-docker-cicd`.
3. Generate a Docker Hub Personal Access Token.
4. Select Read & Write permissions.

Configure credentials in Jenkins:

**Manage Jenkins → Credentials → System → Global credentials → Add Credentials**

Use:

| Field | Value |
|---|---|
| Kind | Username with password |
| Username | Docker Hub username |
| Password | Docker Hub access token |
| ID | dockerhub-creds |
| Description | Docker Hub Credentials |

## 🔄 Step 7: Create Jenkinsfile

Create a file named `Jenkinsfile` in the GitHub repository.

```groovy
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'YOUR_DOCKERHUB_USERNAME/jenkins-docker-cicd'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Downloading source code from GitHub'
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} .
                    docker tag ${IMAGE_NAME}:${BUILD_NUMBER} ${IMAGE_NAME}:latest
                '''
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_TOKEN'
                )]) {
                    sh '''
                        echo "$DOCKER_TOKEN" | docker login \
                        -u "$DOCKER_USER" --password-stdin

                        docker push ${IMAGE_NAME}:${BUILD_NUMBER}
                        docker push ${IMAGE_NAME}:latest

                        docker logout
                    '''
                }
            }
        }

        stage('Deploy on EC2') {
            steps {
                sh '''
                    docker pull ${IMAGE_NAME}:${BUILD_NUMBER}

                    docker rm -f website || true

                    docker run -d \
                    --name website \
                    --restart unless-stopped \
                    -p 80:80 \
                    ${IMAGE_NAME}:${BUILD_NUMBER}
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    sleep 3
                    curl -f http://localhost/
                '''
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline completed successfully!'
        }

        failure {
            echo 'CI/CD Pipeline failed. Check console output.'
        }
    }
}
```

Replace `YOUR_DOCKERHUB_USERNAME` with your actual Docker Hub username.

## 🔗 Step 8: Push Project to GitHub

Initialize Git:

```bash
git init
```

Add project files:

```bash
git add .
```

Commit:

```bash
git commit -m "Initial Jenkins CI CD project"
```

Set branch:

```bash
git branch -M main
```

Connect GitHub repository:

```bash
git remote add origin https://github.com/YOUR_USERNAME/jenkins-docker-cicd.git
```

Push code:

```bash
git push -u origin main
```

## 🔧 Step 9: Configure Jenkins Pipeline

1. Open Jenkins Dashboard.
2. Click New Item.
3. Enter `jenkins-docker-cicd`.
4. Select Pipeline.
5. Click OK.

Configure Pipeline:

| Setting | Value |
|---|---|
| Definition | Pipeline script from SCM |
| SCM | Git |
| Repository URL | GitHub repository URL |
| Branch | */main |
| Script Path | Jenkinsfile |

Save the configuration.

Ensure the Git, Pipeline, and Credentials Binding plugins are installed. Install the GitHub plugin if using its GitHub webhook trigger.

## 🔔 Step 10: Configure GitHub Webhook

In Jenkins:

1. Open the pipeline job.
2. Click Configure.
3. Go to Build Triggers.
4. Enable GitHub hook trigger for GITScm polling.
5. Save.

In GitHub:

1. Open repository Settings.
2. Select Webhooks.
3. Click Add webhook.

Configure:

| Setting | Value |
|---|---|
| Payload URL | http://EC2_PUBLIC_IP:8080/github-webhook/ |
| Content type | application/json |
| Events | Just the push event |
| Active | Enabled |

For production, use HTTPS and restrict access to Jenkins using appropriate network and webhook security controls.

## 🚀 Step 11: Execute CI/CD Pipeline

Open Jenkins Dashboard.

1. Open `jenkins-docker-cicd`.
2. Click Build Now.
3. Open the build number.
4. Select Console Output.
5. Verify that all pipeline stages complete successfully.

Expected pipeline stages:

1. Checkout
2. Build Docker Image
3. Push to Docker Hub
4. Deploy on EC2
5. Verify Deployment

## 🌍 Step 12: Access Website

Open your browser:

```text
http://EC2_PUBLIC_IP
```

The Nginx website should be accessible.

## 🔍 Step 13: Verify Deployment

Check Docker images:

```bash
sudo docker images
```

Check running containers:

```bash
sudo docker ps
```

Check container logs:

```bash
sudo docker logs website
```

Verify website response:

```bash
curl http://localhost
```

## 🔄 Step 14: Test Automatic Deployment

Modify `index.html` with updated content.

Example:

```html
<h1>Welcome to My Automated Jenkins Deployment!</h1>

<h2>Version 2 Successfully Deployed</h2>

<p>Updated using GitHub Webhook and Jenkins CI/CD.</p>
```

Push the changes:

```bash
git add .
git commit -m "Update website version 2"
git push origin main
```

GitHub sends a webhook to Jenkins, triggering a new pipeline build.

Jenkins automatically builds and pushes the updated Docker image and deploys the new container.

Refresh your EC2 public IP to verify the updated website.

## 📊 CI/CD Workflow

| Stage | Description |
|---|---|
| Developer Push | Developer pushes code to GitHub |
| Webhook | GitHub triggers Jenkins |
| Checkout | Jenkins downloads source code |
| Build | Docker image is created |
| Push | Image is uploaded to Docker Hub |
| Deploy | New container is deployed on EC2 |
| Verify | Website HTTP response is checked |

## 🛠️ Troubleshooting Commands

Check Jenkins:

```bash
sudo systemctl status jenkins
```

Check Docker:

```bash
sudo systemctl status docker
```

View Jenkins logs:

```bash
sudo journalctl -u jenkins -f
```

Check containers:

```bash
sudo docker ps -a
```

Check application logs:

```bash
sudo docker logs website
```

Check listening ports:

```bash
sudo ss -tulpn
```

## 🎯 Learning Outcomes

After completing this project, I gained practical experience with:

- Deploying Jenkins on AWS EC2.
- Configuring Jenkins CI/CD pipelines.
- Integrating GitHub with Jenkins.
- Configuring GitHub Webhooks.
- Building custom Docker images.
- Pushing and pulling images from Docker Hub.
- Deploying Nginx containers on AWS EC2.
- Automating application deployments.
- Troubleshooting Linux services and Docker containers.

## 🔮 Future Improvements

- Add automated testing stages.
- Implement Docker image vulnerability scanning.
- Add deployment rollback.
- Configure HTTPS using SSL/TLS.
- Integrate monitoring using Prometheus and Grafana.
- Use separate Jenkins agents and application servers.
- Implement zero-downtime deployment.

---

⭐ If you find this project useful, consider starring the repository!
