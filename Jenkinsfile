pipeline {
    agent any

    tools {
        maven 'mvn-3-5-4'
    }

    environment {
        IMAGE_NUM = "${BUILD_NUMBER}"          // رقم الصورة = رقم الـ build
        GITHUB_CREDS = credentials("github")   // GitHub access token
        DOCKER_CREDS = credentials("docker")   // DockerHub access token (Secret Text)
    }

    stages {
        stage("Checkout Code") {
            steps {
                git(
                    branch: 'main',
                    url: 'https://github.com/Mostamohamed/lab2-cicd.git',
                    credentialsId: 'github'
                )
            }
        }

        stage("Build App") {
            steps {
                script {
                    mvnBuild("clean package -DskipTests")
                }
            }
        }

        stage("Test App") {
            steps {
                script {
                    mvnTest()
                }
            }
        }

        stage("Archive Jar") {
            steps {
                archiveArtifacts artifacts: 'target/*.jar', followSymlinks: false
            }
        }

        stage("Build Docker Image") {
            steps {
                script {
                    dockerBuild("mostafamohamed2001/lab2-cicd", "v${IMAGE_NUM}")
                }
            }
        }

        stage("Docker Login") {
            steps {
                script {
                    dockerLoginWithToken("mostafamohamed2001", "${DOCKER_CREDS}")
                }
            }
        }

        stage("Docker Push") {
            steps {
                script {
                    dockerPush("mostafamohamed2001/lab2-cicd", "v${IMAGE_NUM}")
                }
            }
        }
    }

    post {
        always {
            cleanWs()
        }
        success {
            echo "✅ Build & Push success"
        }
        failure {
            echo "❌ Build failed"
        }
    }
}

//
// ----------- Helper Functions ------------
//

// Maven build function
def mvnBuild(option) {
    sh "mvn ${option}"
}

// Maven test function
def mvnTest() {
    sh "mvn test"
}

// Docker login using Access Token
def dockerLoginWithToken(username, token) {
    sh "echo ${token} | docker login -u ${username} --password-stdin"
}

// Docker build
def dockerBuild(imageName, imageTag) {
    sh "docker build -t ${imageName}:${imageTag} ."
}

// Docker push
def dockerPush(imageName, imageTag) {
    sh "docker push ${imageName}:${imageTag}"
}
