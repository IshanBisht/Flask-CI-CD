pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'flask-app:latest'
        CONTAINER_NAME = 'flask-app-container'
    }

    stages {
        stage('Checkout') {
            steps {
                echo "Pulling code from GitHub"
                git branch: 'main', url: 'https://github.com/IshanBisht/Flask-CI-CD.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                echo "Building Docker image"
                sh """
                    docker build -t $DOCKER_IMAGE .
                    echo "Docker image built successfully"
                    docker images | grep flask-app
                """
            }
        }

        stage('Deploy Container') {
            steps {
                echo "Deploying Flask container..."
                sh """
                    docker stop $CONTAINER_NAME || true
                    docker rm $CONTAINER_NAME || true
                    docker run -d --name $CONTAINER_NAME -p 5000:5000 $DOCKER_IMAGE
                    echo "Flask app container is running"
                    docker ps | grep $CONTAINER_NAME
                """
            }
        }
    }

    post {
        success {
            echo "CI/CD pipeline completed successfully"
        }
        failure {
            echo "CI/CD pipeline failed."
        }
    }
}
