# 🚀 HireHub: Automated CI/CD Pipeline with Jenkins

![Jenkins](https://img.shields.io/badge/Jenkins-CI%2FCD-D24939?logo=jenkins&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Container-2496ED?logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-EC2-232F3E)
![Nginx](https://img.shields.io/badge/Nginx-Web%20Server-009639?logo=nginx&logoColor=white)

A static careers website that Jenkins builds into a Docker image and deploys to a separate server.

## 📌 Overview
The project separates **control**, **build** and **deployment** across three AWS EC2 servers. One click on **Build Now** takes the latest code from GitHub to the live site.

## 🔄 Workflow

```mermaid
flowchart LR
    A[Developer] -->|commit| B[GitHub]
    B --> C[Jenkins Server]
    C -->|build job| D[Build Server]
    D -->|docker push| E[(Docker Hub)]
    C -->|deploy job| F[Deployment Server]
    E -->|docker pull| F
    F -->|port 9090| G[Live Website]
```

1. The developer commits code to the `main` branch.
2. **Build Now** starts the Jenkins pipeline.
3. The build server checks out the code and builds the Docker image.
4. It logs in to Docker Hub and pushes the image.
5. The deployment server pulls the latest image.
6. The old container is replaced with a new one.
7. `curl` confirms that the website is running.

## 🖥️ Infrastructure

| Server | Responsibility | Installed | Ports |
|---|---|---|---|
| Jenkins | Manages the pipeline | Java, Jenkins | 22, 8080 |
| `build-server` | Builds and pushes images | Java, Git, Docker | 22 |
| `deploy-server` | Runs the website | Java, Docker, curl | 22, 9090 |

## 📂 Project Structure

```text
company-website/
├── index.html     # Web page and script
├── style.css      # Design
├── Dockerfile     # Image instructions
├── Jenkinsfile    # Pipeline definition
└── README.md      # Documentation
```

## 🐳 Dockerfile

```dockerfile
FROM nginx:alpine
COPY index.html style.css /usr/share/nginx/html/
EXPOSE 80
```

## ⚙️ Setup
1. Connect both agents to Jenkins with the labels `build-server` and `deploy-server`.
2. Add a Docker Hub access token in Jenkins with the ID `dockerhub-credentials`.
3. Create a **Pipeline** job using **Pipeline script from SCM**, branch `*/main`, script path `Jenkinsfile`.
4. Click **Build Now**.
5. Open `http://DEPLOYMENT-PUBLIC-IP:9090`.

## 🔐 Security
- Docker Hub credentials are stored in Jenkins, not in the code.
- The pipeline logs out of Docker Hub after pushing.
- Docker daemon ports are not exposed.

## ✨ Website Features
Company search, image slider, career page links, demo login and sign-up (nothing is saved), and email and WhatsApp buttons.

## 👤 Author
**Muhammad Adhinan**, Aspiring DevOps Engineer
[GitHub](https://github.com/Adinan01) · [LinkedIn](https://www.linkedin.com/in/muhammad-adhinan-5107283aa/)
