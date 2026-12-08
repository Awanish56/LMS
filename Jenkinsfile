pipeline {
    agent any

    environment {
        // References the SonarQube Scanner tool configured in Jenkins Global Tool Configuration
        SONAR_TOKEN = credentials('sonerqubescanner')
    }

    stages {
        stage('Git Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/Awanish56/LMS.git'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                // Wraps the step with your SonarQube server configuration defined in Jenkins System Settings
                withSonarQubeEnv('MySonarQubeServer') {
                    bat '''
                        sonar-scanner ^
                            -D"sonar.projectKey=LMS" ^
                            -D"sonar.sources=./client" ^
                            -D"sonar.host.url=http://localhost:9000" ^
                            -D"sonar.exclusions=**/node_modules/**,**/build/**"
                    '''
                }
            }
        }

        stage('Build Images') {
            steps {
                bat '''
                    docker build -t awanish56/lms-frontend:latest ./client
                    docker build -t awanish56/lms-backend:latest ./server
                '''
            }
        }

        stage('Push DockerHub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    bat '''
                        
                        
                        docker push awanish56/lms-frontend:latest
                        docker push awanish56/lms-backend:latest
                        docker logout
                    '''
                }
            }
        }
    }
}