pipeline {
    agent any

    environment {
        AWS_REGION = 'ap-south-1'
        ECR_REGISTRY = '880337793688.dkr.ecr.ap-south-1.amazonaws.com'
        ECR_IMAGE = '880337793688.dkr.ecr.ap-south-1.amazonaws.com/devopsecr-todoapp-project:jenkins-build'
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Code checkout successful'
            }
        }

        stage('Python Syntax Check') {
            steps {
                sh 'python3 -m py_compile app.py'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t "$ECR_IMAGE" .'
            }
        }

        stage('ECR Login') {
            steps {
                sh '''
                    aws ecr get-login-password --region "$AWS_REGION" |
                    docker login --username AWS --password-stdin "$ECR_REGISTRY"
                '''
            }
        }

        stage('Push to ECR') {
            steps {
                sh 'docker push "$ECR_IMAGE"'
            }
        }
    }
}
