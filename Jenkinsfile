pipeline {
    agent any

    options {
        timestamps()
        timeout(time: 20, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    parameters {
        booleanParam(name: 'PUSH_IMAGE', defaultValue: flase, description: 'Push the image to the registry')
    }

    environment {
        IMAGE_NAME = 'cicd-demo-app'
        IMAGE_TAG = "${env.BUILD_NUMBER}"
        REGISTRY = 'ghcr.io/devops-nikita'
    }

    stages{
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Unit tests') {
            agent {
                docker {
                    image 'python:3.12-slim'
                    reuseNode true
                }
            }
            environment {
                HOME = "${env.WORKSPACE}"
            }
            steps {
                sh 'pip install --user -r requirements-dev.txt'
                sh 'python -m pytest'
            }
        }
        
        stage('Build image') {
            steps {
                sh 'docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .' 
            }
        }

        stage('Push image') {
            when {
                expression { return param.PUSH_IMAGE }
            }
            steps {
                withCredentials([usernamePassword(credentialsId: 'ghcr-credentials', usernameVariable: 'REG_USER', passwordVariable: 'REG_PASS')]) {
                    sh '''
                        echo "$REG_PASS" | docker login ghcr.io -u "$REG_USER" --password-stdin
                        docker tag ${IMAGE_NAME}:${IMAGE_TAG} ${REGISTRY}/${IMAGE_NAME}:${IAMGE_TAG}
                        docker push ${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG} 
                        '''
                    }
                }
            }
        }

        post {
            always {
                sh 'docker image prune -f || true'
            }
            success {
                echo "Build ${env.BUILD_NUMBER} passed"
            }
            failure {
                echo "Build ${env.BUILD_NUMBER} failed"
            }
        }
    }