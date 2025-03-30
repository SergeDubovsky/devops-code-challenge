pipeline {
    agent {
        label 'docker'
    }
    
    environment {
        // These will be dynamically populated from Terraform outputs
        ECR_BACKEND_REPO = "${params.BACKEND_REPO_URL}"
        ECR_FRONTEND_REPO = "${params.FRONTEND_REPO_URL}"
        BACKEND_IMAGE = "${params.BACKEND_REPO_URL}:${env.BUILD_NUMBER}"
        FRONTEND_IMAGE = "${params.FRONTEND_REPO_URL}:${env.BUILD_NUMBER}"
        AWS_REGION = "us-east-1"
        BACKEND_URL = "${params.BACKEND_URL}"
    }
    
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        
        stage('Build Backend') {
            steps {
                dir('backend') {
                    sh "docker build -t ${BACKEND_IMAGE} ."
                }
            }
        }
        
        stage('Build Frontend') {
            steps {
                dir('frontend') {
                    sh "docker build --build-arg API_URL=http://${BACKEND_URL}/ -t ${FRONTEND_IMAGE} ."
                }
            }
        }
        
        stage('Push to ECR') {
            steps {
                withAWS(credentials: 'aws-credentials', region: "${AWS_REGION}") {
                    sh "aws ecr get-login-password --region ${AWS_REGION} | docker login --username AWS --password-stdin ${ECR_BACKEND_REPO.split('/')[0]}"
                    sh "docker push ${BACKEND_IMAGE}"
                    sh "docker push ${FRONTEND_IMAGE}"
                }
            }
        }
        
        stage('Deploy') {
            steps {
                withAWS(credentials: 'aws-credentials', region: "${AWS_REGION}") {
                    sh "aws ecs update-service --cluster ${params.ECS_CLUSTER_NAME} --service ${params.BACKEND_SERVICE_NAME} --force-new-deployment"
                    sh "aws ecs update-service --cluster ${params.ECS_CLUSTER_NAME} --service ${params.FRONTEND_SERVICE_NAME} --force-new-deployment"
                }
            }
        }
    }
    
    post {
        always {
            // Clean up local Docker images to avoid filling up disk space
            sh "docker rmi ${BACKEND_IMAGE} ${FRONTEND_IMAGE} || true"
        }
    }
}