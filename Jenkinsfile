pipeline {
    agent any

    environment {
        AWS_REGION = 'ap-south-1'
        ECR_REGISTRY = '880337793688.dkr.ecr.ap-south-1.amazonaws.com'
        ECR_IMAGE = '880337793688.dkr.ecr.ap-south-1.amazonaws.com/devopsecr-todoapp-project:jenkins-build'
        DEPLOY_HOST = '13.203.94.37'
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

        stage('SonarQube Analysis') {
            steps {
                script {
                    def scannerHome = tool 'SonarScanner'

                    withSonarQubeEnv('SonarQube') {
                        sh """
                            ${scannerHome}/bin/sonar-scanner \
                            -Dsonar.host.url=-Dsonar.host.url=http://172.17.0.1:9000 \
                            -Dsonar.token=\$SONAR_AUTH_TOKEN
                        """
                    }
                }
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
                withCredentials([
                    file(credentialsId: 'ec2-ssh-key', variable: 'SSH_KEY')
                ]) {
                    sh '''
                        set -e

                        echo "Connecting to EC2..."

                        ssh -i "$SSH_KEY" \
                            -o BatchMode=yes \
                            -o StrictHostKeyChecking=accept-new \
                            -o ConnectTimeout=10 \
                            ubuntu@"$DEPLOY_HOST" \
                            "bash -s -- '$ECR_IMAGE' '$AWS_REGION' '$ECR_REGISTRY'" <<'REMOTE'

                        set -euo pipefail

                        IMAGE="$1"
                        REGION="$2"
                        REGISTRY="$3"

                        echo "Logging into ECR..."
                        aws ecr get-login-password --region "$REGION" |
                            docker login --username AWS --password-stdin "$REGISTRY"

                        echo "Pulling latest image..."
                        docker pull "$IMAGE"

                        mkdir -p /home/ubuntu/todo-app/instance

                        OLD_CONTAINER=0

                        if docker inspect todo-app-prod >/dev/null 2>&1; then

                            if docker inspect todo-app-prod-previous >/dev/null 2>&1; then
                                echo "Previous backup container already exists. Stopping deployment."
                                exit 1
                            fi

                            echo "Backing up current container..."
                            docker stop todo-app-prod
                            docker rename todo-app-prod todo-app-prod-previous
                            OLD_CONTAINER=1
                        fi

                        echo "Starting new application..."

                        if ! docker run -d \
                            --name todo-app-prod \
                            --restart unless-stopped \
                            -p 5000:5000 \
                            -v /home/ubuntu/todo-app/instance:/app/instance \
                            "$IMAGE"; then

                            echo "Container startup failed."

                            if [ "$OLD_CONTAINER" -eq 1 ]; then
                                docker rename todo-app-prod-previous todo-app-prod
                                docker start todo-app-prod
                            fi

                            exit 1
                        fi

                        echo "Checking application health..."

                        for attempt in $(seq 1 10); do

                            if curl -fsS http://127.0.0.1:5000/health >/dev/null; then
                                echo "Deployment successful!"

                                if [ "$OLD_CONTAINER" -eq 1 ]; then
                                    docker rm todo-app-prod-previous
                                fi

                                exit 0
                            fi

                            sleep 3
                        done

                        echo "Health check failed. Rolling back..."

                        docker logs todo-app-prod --tail 50 || true
                        docker rm -f todo-app-prod || true

                        if [ "$OLD_CONTAINER" -eq 1 ]; then
                            docker rename todo-app-prod-previous todo-app-prod
                            docker start todo-app-prod
                            echo "Previous application restored."
                        fi

                        exit 1

REMOTE
                    '''
                }
            }
        }
    }
}
