
pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        APP_NAME = 'carepoint'
        IMAGE_NAME = 'carepoint-app'
        COMPOSE_FILE = 'compose.yaml'
    }

    stages {

        stage('1. Checkout Code') {
            steps {
                git branch: 'master',
                    url: 'https://github.com/Hi-Rakesh05/sample_hospital'
            }
        }

        stage('2. Install Dependencies') {
            steps {
                sh '''
                    echo "Installing application dependencies..."
                    npm ci
                '''
            }
        }

        stage('3. Run Backend Tests') {
            steps {
                sh '''
                    echo "Running backend tests..."
                    npm test
                '''
            }
        }

        stage('4. Build Frontend') {
            steps {
                sh '''
                    echo "Building frontend..."
                    npm run build
                    test -d frontend/dist
                '''
            }
        }

        stage('5. Validate Docker Compose') {
            steps {
                sh '''
                    echo "Validating Docker Compose..."
                    test -f Dockerfile
                    test -f compose.yaml
                    docker compose config -q
                '''
            }
        }

        stage('6. Build Docker Image') {
            steps {
                sh '''
                    echo "Building Docker image..."
                    docker compose build app
                '''
            }
        }

        stage('7. Deploy Application') {
            steps {
                sh '''
                    echo "Deploying CarePoint..."
                    docker compose up -d --no-deps app
                '''
            }
        }

        stage('8. Verify Deployment') {
            steps {
                sh '''
                    echo "Checking application container..."
                    docker compose ps app

                    echo "Waiting for application..."
                    for i in $(seq 1 20); do
                        if curl -fsS http://localhost/ > /dev/null; then
                            echo "CarePoint deployment successful!"
                            exit 0
                        fi
                        sleep 3
                    done

                    echo "Application health check failed"
                    docker compose logs --tail=100 app
                    exit 1
                '''
            }
        }
    }

    post {
        success {
            echo 'CarePoint CI/CD Pipeline completed successfully!'
            echo 'Application URL: http://YOUR_PUBLIC_IP'
        }

        failure {
            echo 'CarePoint CI/CD Pipeline failed. Check Jenkins console output.'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}

pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        APP_NAME = 'carepoint'
        IMAGE_NAME = 'carepoint-app'
        COMPOSE_FILE = 'compose.yaml'
    }

    stages {

        stage('1. Checkout Code') {
            steps {
                git branch: 'master',
                    url: 'https://github.com/Hi-Rakesh05/sample_hospital'
            }
        }

        stage('2. Install Dependencies') {
            steps {
                sh '''
                    echo "Installing application dependencies..."
                    npm ci
                '''
            }
        }

        stage('3. Run Backend Tests') {
            steps {
                sh '''
                    echo "Running backend tests..."
                    npm test
                '''
            }
        }

        stage('4. Build Frontend') {
            steps {
                sh '''
                    echo "Building frontend..."
                    npm run build
                    test -d frontend/dist
                '''
            }
        }

        stage('5. Validate Docker Compose') {
            steps {
                sh '''
                    echo "Validating Docker Compose..."
                    test -f Dockerfile
                    test -f compose.yaml
                    docker compose config -q
                '''
            }
        }

        stage('6. Build Docker Image') {
            steps {
                sh '''
                    echo "Building Docker image..."
                    docker compose build app
                '''
            }
        }

        stage('7. Deploy Application') {
            steps {
                sh '''
                    echo "Deploying CarePoint..."
                    docker compose up -d --no-deps app
                '''
            }
        }

        stage('8. Verify Deployment') {
            steps {
                sh '''
                    echo "Checking application container..."
                    docker compose ps app

                    echo "Waiting for application..."
                    for i in $(seq 1 20); do
                        if curl -fsS http://localhost/ > /dev/null; then
                            echo "CarePoint deployment successful!"
                            exit 0
                        fi
                        sleep 3
                    done

                    echo "Application health check failed"
                    docker compose logs --tail=100 app
                    exit 1
                '''
            }
        }
    }

    post {
        success {
            echo 'CarePoint CI/CD Pipeline completed successfully!'
            echo 'Application URL: http://YOUR_PUBLIC_IP'
        }

        failure {
            echo 'CarePoint CI/CD Pipeline failed. Check Jenkins console output.'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}
