pipeline {
    agent any

    stages {

        stage('Clone Repository') {
            steps {
                checkout scm
            }
        }

        stage('Build Backend Docker Image') {
            steps {
                script {
                    docker.build("backend-image", "./backend")
                }
            }
        }

        stage('Pull Nginx Image') {
            steps {
                sh 'docker pull nginx'
            }
        }

        stage('Success') {
            steps {
                echo "Lab 6 Pipeline Executed Successfully!"
            }
        }
    }
}