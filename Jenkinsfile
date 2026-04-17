pipeline {
    agent any

    environment {
        IMAGE_NAME = "fastapi-eval"
        CONTAINER_NAME = "fastapi-app"
    }

    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/RohitPatil18/docker-fastapi-test.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $IMAGE_NAME .'
            }
        }

        stage('Stop Existing Container') {
            steps {
                sh '''
                docker rm -f $CONTAINER_NAME || true
                '''
            }
        }

        stage('Deploy Container') {
            steps {
                sh '''
                docker run -d \
                  --name $CONTAINER_NAME \
                  -p 8000:8000 \
                  -v $(pwd)/data:/app/data \
                  $IMAGE_NAME
                '''
            }
        }

        stage('Health Check') {
            steps {
                sh 'sleep 10'
                sh 'curl http://localhost:8000/'
            }
        }
    }
}