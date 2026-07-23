pipeline {
    agent any

    stages {
        stage('Clone') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t jenkins-demo .'
            }
        }

        stage('Deploy Container') {
            steps {
                sh '''
                docker rm -f jenkins-demo-container || true
                docker run -d --name jenkins-demo-container -p 8090:80 jenkins-demo
                '''
            }
        }
    }
}
