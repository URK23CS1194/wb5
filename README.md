# wb5
Configure a Jenkins pipeline to automate the building and deployment of a Dockerized application from GitHub.





---

## ✅ **Aim**

To configure a **Jenkins Pipeline** to automate the **build, push, and deployment** of a Dockerized application from a **GitHub repository** using Jenkins and Docker.

---

## 📖 **Description**

This experiment demonstrates a **CI/CD (Continuous Integration and Continuous Deployment) pipeline** using **Jenkins**.

The pipeline performs the following tasks:

* Pulls source code from **GitHub**
* Builds a **Docker image**
* Pushes the image to **Docker Hub**
* Deploys the container automatically

Jenkins runs inside a **Docker container**, and Docker socket is mounted so it can directly build and run Docker images without installing Docker separately on the host system.

This setup helps automate software delivery and reduces manual deployment effort.

---

## 🛠️ **Procedure**

---

### 1️⃣ Start Jenkins in Docker

```bash id="jenkins1"
docker volume create jenkins-data
```

```bash id="jenkins2"
docker run -d \
  --name jenkins \
  -p 8080:8080 -p 50000:50000 \
  -v jenkins-data:/var/jenkins_home \
  -v /var/run/docker.sock:/var/run/docker.sock \
  jenkins/jenkins:lts
```

👉 Get admin password:

```bash id="jenkins3"
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

👉 Open Jenkins:

```
http://localhost:8080
```

Install suggested plugins + **Docker Pipeline Plugin**

---

### 2️⃣ Install Docker inside Jenkins container

```bash id="jenkins4"
docker exec -u root jenkins bash -c "apt-get update && apt-get install -y docker.io"
```

---

### 3️⃣ Add Credentials in Jenkins

* Go to **Manage Jenkins → Credentials**
* Add **Docker Hub username & password**
* Credential ID:

```
dockerhub-creds
```

---

### 4️⃣ Create Jenkins Pipeline Job

* Jenkins Dashboard → **New Item**
* Choose → **Pipeline**
* Select → **Pipeline script from SCM**
* Add GitHub repository URL

---

### 5️⃣ Jenkinsfile (Add in GitHub repo root)

```groovy id="jenkinsfile1"
pipeline {
    agent any

    environment {
        IMAGE_NAME = "myapp"
        DOCKER_HUB_USER = "<your-dockerhub-username>"
    }

    stages {

        stage('Clone') {
            steps {
                git branch: 'main',
                url: 'https://github.com/<username>/<repo>.git'
            }
        }

        stage('Build Image') {
            steps {
                sh 'docker build -t $DOCKER_HUB_USER/$IMAGE_NAME:latest .'
            }
        }

        stage('Push to Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                    echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin
                    docker push $DOCKER_HUB_USER/$IMAGE_NAME:latest
                    '''
                }
            }
        }

        stage('Deploy') {
            steps {
                sh 'docker run -d -p 5000:5000 $DOCKER_HUB_USER/$IMAGE_NAME:latest'
            }
        }
    }
}
```

---

### 6️⃣ Run Pipeline

* Click **Build Now**
* Jenkins will:

  1. Clone GitHub repo
  2. Build Docker image
  3. Push to Docker Hub
  4. Deploy container

---

## 🎯 **Result**

A fully automated **CI/CD pipeline using Jenkins and Docker** was successfully configured, which builds and deploys a Dockerized application directly from GitHub to production.

---

If you want, I can also give:
✔ Simple diagram of Jenkins pipeline
✔ Viva questions (very important)
✔ Easy memory trick to remember all steps in 1 minute
