pipeline {
    agent {
        label 'linux docker'  // Use EC2 agents with both 'linux' and 'docker' labels
    }
    
    // Define all parameters directly in the Jenkinsfile
    parameters {
        string(name: 'BACKEND_REPO_URL', defaultValue: '', description: 'ECR URL for backend repository')
        string(name: 'FRONTEND_REPO_URL', defaultValue: '', description: 'ECR URL for frontend repository')
        string(name: 'BACKEND_URL', defaultValue: '', description: 'Public URL for the backend service (for frontend to connect to)')
        string(name: 'ECS_CLUSTER_NAME', defaultValue: 'lightfeather-cluster', description: 'ECS Cluster name')
        string(name: 'BACKEND_SERVICE_NAME', defaultValue: 'lightfeather-backend', description: 'ECS Backend service name')
        string(name: 'FRONTEND_SERVICE_NAME', defaultValue: 'lightfeather-frontend', description: 'ECS Frontend service name')
        string(name: 'DEPLOY_ENVIRONMENT', defaultValue: 'dev', description: 'Deployment environment (dev, test, prod)')
        string(name: 'INFRASTRUCTURE_JOB', defaultValue: 'lightfeather-infrastructure', description: 'Infrastructure Jenkins job name')
    }
    
    environment {
        // These will be dynamically populated from parameters
        ECR_BACKEND_REPO = "${params.BACKEND_REPO_URL}"
        ECR_FRONTEND_REPO = "${params.FRONTEND_REPO_URL}"
        // Add environment to image tag for better tracking
        BACKEND_IMAGE = "${params.BACKEND_REPO_URL}:${params.DEPLOY_ENVIRONMENT}-${env.BUILD_NUMBER}"
        FRONTEND_IMAGE = "${params.FRONTEND_REPO_URL}:${params.DEPLOY_ENVIRONMENT}-${env.BUILD_NUMBER}"
        AWS_REGION = "us-east-1"
        BACKEND_URL = "${params.BACKEND_URL}"
    }
    
    stages {
        stage('Get Infrastructure Info') {
            steps {
                // Copy outputs from the latest successful infrastructure build
                copyArtifacts(
                    projectName: params.INFRASTRUCTURE_JOB,
                    selector: lastSuccessful()
                )
                
                script {
                    def outputs = readJSON file: "environments/${params.DEPLOY_ENVIRONMENT}/outputs.json"
                    env.BACKEND_REPO_URL = outputs.backend_repository_url.value
                    env.FRONTEND_REPO_URL = outputs.frontend_repository_url.value
                    env.BACKEND_URL = outputs.backend_url.value
                    env.ECS_CLUSTER_NAME = outputs.ecs_cluster_name.value
                }
            }
        }
        
        stage('Checkout') {
            steps {
                // Checkout the GitHub repository containing both frontend and backend
                checkout scm
            }
        }
        
        stage('Build Backend') {
            steps {
                // Navigate to backend directory and build Docker image
                dir('backend') {
                    sh "docker build -t ${BACKEND_IMAGE} ."
                    sh "echo 'Backend image built: ${BACKEND_IMAGE}'"
                }
            }
        }
        
        stage('Build Frontend') {
            steps {
                // Navigate to frontend directory and build Docker image
                // Inject backend URL as build argument for proper API configuration
                dir('frontend') {
                    sh "docker build -t ${FRONTEND_IMAGE} --build-arg API_URL=${BACKEND_URL} ."
                    sh "echo 'Frontend image built: ${FRONTEND_IMAGE}'"
                }
            }
        }
        
        stage('Push to ECR') {
            steps {
                // Use EC2 instance role instead of explicit credentials
                sh "aws ecr get-login-password --region ${AWS_REGION} | docker login --username AWS --password-stdin ${ECR_BACKEND_REPO.split('/')[0]}"
                sh "docker push ${BACKEND_IMAGE}"
                sh "docker push ${FRONTEND_IMAGE}"
                sh "echo 'Images pushed to ECR successfully'"
            }
        }
        
        stage('Deploy to ECS') {
            steps {
                // Use EC2 instance role instead of explicit credentials
                sh "aws ecs update-service --cluster ${params.ECS_CLUSTER_NAME} --service ${params.BACKEND_SERVICE_NAME} --force-new-deployment"
                sh "aws ecs update-service --cluster ${params.ECS_CLUSTER_NAME} --service ${params.FRONTEND_SERVICE_NAME} --force-new-deployment"
                sh "echo 'ECS services updated successfully'"
            }
        }
    }
    
    post {
        always {
            // Clean up Docker images to prevent disk space issues on agents
            sh "docker rmi ${BACKEND_IMAGE} ${FRONTEND_IMAGE} || true"
            sh "echo 'Cleaned up Docker images'"
        }
        success {
            echo "Pipeline completed successfully! App deployed to ${params.DEPLOY_ENVIRONMENT}"
        }
        failure {
            echo "Pipeline failed! Check logs for details"
        }
    }
}