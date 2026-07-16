pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t simple-chat11 .'
            }
        }

        stage('Run Container') {
            steps {
                bat 'docker rm -f simple-chat11-container || exit 0'
                bat 'docker run -d -p 3000:3000 --name simple-chat11-container simple-chat11'
            }
        }
    }
}