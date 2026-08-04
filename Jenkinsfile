pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
        timeout(time: 30, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '10', artifactNumToKeepStr: '5'))
    }

    parameters {
        string(name: 'IMAGE_TAG', defaultValue: 'latest', description: 'Docker image tag')
        choice(name: 'ENVIRONMENT', choices: ['dev','qa','prod'], description: 'Deployment environment')
        booleanParam(name: 'DEPLOY', defaultValue: true, description: 'Deploy application')
    }

    environment {
        IMAGE_NAME='jenkins-demo'
        CONTAINER_NAME='jenkins-demo-container'
        PORT='8090'
    }

    triggers {
        cron('H 2 * * 0')
    }

    stages {
        stage('Pipeline Info'){
            steps{
                echo "Job: ${env.JOB_NAME}"
                echo "Build: ${env.BUILD_NUMBER}"
                echo "Workspace: ${env.WORKSPACE}"
            }
        }

        stage('Checkout Code'){
            steps{
                checkout scm
            }
        }

        stage('Verify Workspace'){
            steps{
                sh 'pwd'
                sh 'ls -la'
            }
        }

        stage('Print Environment'){
            steps{
                sh 'printenv | sort'
            }
        }

        stage('Verify Docker'){
            steps{
                sh 'docker --version'
                sh 'docker images'
            }
        }

        stage('Build Docker Image'){
            steps{
                retry(2){
                    sh 'docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .'
                }
            }
        }

        stage('Verify Docker Image'){
            steps{
                sh 'docker images | grep ${IMAGE_NAME}'
            }
        }

        stage('Remove Old Container'){
            steps{
                catchError(buildResult: 'SUCCESS', stageResult: 'FAILURE'){
                    sh 'docker rm -f ${CONTAINER_NAME} || true'
                }
            }
        }

        stage('Deploy'){
            when{
                expression { return params.DEPLOY }
            }
            steps{
                sh 'docker run -d --name ${CONTAINER_NAME} -p ${PORT}:80 ${IMAGE_NAME}:${IMAGE_TAG}'
            }
        }

        stage('Health Check'){
            steps{
                timeout(time:2, unit:'MINUTES'){
                    sh 'sleep 5'
                    sh 'curl http://localhost:${PORT}'
                }
            }
        }

        stage('Container Logs'){
            steps{
                sh 'docker logs ${CONTAINER_NAME} || true'
            }
        }

        stage('Inspect Container'){
            steps{
                script{
                    sh 'docker inspect ${CONTAINER_NAME} || true'
                }
            }
        }

        stage('Workspace Review'){
            steps{
                dir("${WORKSPACE}"){
                    sh 'ls -R'
                }
            }
        }

        stage('Archive Build Info'){
            steps{
                sh """
                echo "Build=${BUILD_NUMBER}" > build-info.txt
                echo "Job=${JOB_NAME}" >> build-info.txt
                echo "Env=${ENVIRONMENT}" >> build-info.txt
                """
                archiveArtifacts artifacts: 'build-info.txt', fingerprint: true
            }
        }

        stage('Summary'){
            steps{
                script{
                    echo "Pipeline completed successfully."
                }
            }
        }
    }

    post{
        always{
            echo 'Pipeline Finished'
        }
        success{
            echo 'SUCCESS'
            sh 'docker ps'
        }
        failure{
            echo 'FAILURE'
            sh 'docker ps -a || true'
        }
        unstable{
            echo 'UNSTABLE'
        }
        changed{
            echo 'Build status changed'
        }
        cleanup{
            sh 'docker image prune -f || true'
        }
    }
}
