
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

        stage('Deploy to EC2') {
            steps {
                sh '''
                    set -e

                    echo "Pulling latest image..."
                    docker pull "$ECR_IMAGE"

                    echo "Preparing previous container..."
                    docker rm -f todo-app-prod-previous 2>/dev/null || true

                    if docker inspect todo-app-prod >/dev/null 2>&1; then
                        docker stop todo-app-prod
                        docker rename todo-app-prod todo-app-prod-previous
                    fi

                    echo "Starting new application..."
                    if ! docker run -d \
                        --name todo-app-prod \
                        --restart unless-stopped \
                        -p 5000:5000 \
                        -v /home/ubuntu/todo-app/instance:/app/instance \
                        "$ECR_IMAGE"; then

                        docker rm -f todo-app-prod 2>/dev/null || true
                        docker rename todo-app-prod-previous todo-app-prod
                        docker start todo-app-prod
                        exit 1
                    fi

                    echo "Checking application health..."

                    for attempt in 1 2 3 4 5 6 7 8 9 10; do
                        if curl -fsS http://localhost:5000/ >/dev/null; then
                            echo "Deployment successful!"
                            docker rm -f todo-app-prod-previous 2>/dev/null || true
                            exit 0
                        fi
                        sleep 3
                    done

                    echo "Health check failed. Rolling back..."

                    docker rm -f todo-app-prod 2>/dev/null || true
                    docker rename todo-app-prod-previous todo-app-prod
                    docker start todo-app-prod

                    exit 1
                '''
            }
        }
    }
}

