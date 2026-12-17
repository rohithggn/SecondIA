
pipeline {
    agent any

    tools {
        maven 'Maven-3.10'
        jdk 'JDK21'
    }

    stages {
        stage('Git Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/rohithggn/SecondIA.git'
            }
        }

        stage('Build') {
            steps {
                bat 'mvn clean package'
            }
        }

        stage('JUnit Testing') {
            steps {
                bat 'mvn test'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    bat 'mvn org.sonarsource.scanner.maven:sonar-maven-plugin:5.1.0.4751:sonar -Dsonar.projectKey=SecondIA'
                }
            }
        }

        stage('Docker Build and Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USERNAME',
                    passwordVariable: 'DOCKER_PASSWORD'
                )]) {
                    bat '''
                    @echo off
                    echo %DOCKER_PASSWORD%| docker login -u %DOCKER_USERNAME% --password-stdin
                    docker build -t %DOCKER_USERNAME%/secondia:latest .
                    docker push %DOCKER_USERNAME%/secondia:latest
                    docker logout
                    '''
                }
            }
        }
    }

    post {
        always {
            junit '**/target/surefire-reports/*.xml'
        }

        success {
            echo 'Build, testing, SonarQube analysis and Docker push completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check console output.'
        }
    }
}
