
pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        COMPOSE_PROJECT = 'sample_hospital'
        APP_DIR = '/home/ubuntu/sample_hospital'
        COMPOSE_FILE = "${WORKSPACE}/compose.yaml"
    }

    stages {
        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Install Dependencies') {
            steps {
                sh 'npm ci'
            }
        }

        stage('3. Run Backend Tests') {
            steps {
                sh 'npm test'
            }
        }

        stage('4. Build Frontend') {
            steps {
                sh '''
                    npm run build
                    test -d frontend/dist
                '''
            }
        }

        stage('5. Validate Deployment Configuration') {
            steps {
                sh '''
                    test -f Dockerfile
                    test -f compose.yaml
                    test -r "$APP_DIR/.env"

                    docker compose \
                      -p "$COMPOSE_PROJECT" \
                      --env-file "$APP_DIR/.env" \
                      -f "$COMPOSE_FILE" \
                      config -q

                    echo "Configuration validation successful"
                '''
            }
        }

        stage('6. Build Docker Image') {
            steps {
                sh '''
                    docker compose \
                      -p "$COMPOSE_PROJECT" \
                      --env-file "$APP_DIR/.env" \
                      -f "$COMPOSE_FILE" \
                      build app
                '''
            }
        }

        stage('7. Deploy CarePoint') {
            steps {
                sh '''
                    docker compose \
                      -p "$COMPOSE_PROJECT" \
                      --env-file "$APP_DIR/.env" \
                      -f "$COMPOSE_FILE" \
                      up -d --no-deps app
                '''
            }
        }

        stage('8. Verify Deployment') {
            steps {
                sh '''
                    for i in $(seq 1 20); do
                        if curl -fsS http://localhost/ > /dev/null; then
                            echo "CarePoint deployment successful!"
                            docker ps
                            exit 0
                        fi
                        sleep 3
                    done

                    docker logs --tail 100 carepoint-app
                    exit 1
                '''
            }
        }
    }

    post {
        success {
            echo 'CarePoint CI/CD Pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed. Check Console Output.'
        }
        always {
            echo 'Pipeline execution finished.'
        }
    }
}
