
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
                    bat 'mvn sonar:sonar -Dsonar.projectKey=SecondIA'
                }
            }
        }
    }

    post {
        always {
            junit '**/target/surefire-reports/*.xml'
        }

        success {
            echo 'Build and SonarQube analysis completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check console output.'
        }
    }
}
