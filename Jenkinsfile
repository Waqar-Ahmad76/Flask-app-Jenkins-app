pipeline {
    agent any

    environment {
        APP_DIR = '/opt/flaskapp'
        SERVICE = 'flaskapp'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh '''
                    python3 -m venv venv
                    . venv/bin/activate
                    pip install --upgrade pip
                    pip install -r requirements.txt
                '''
            }
        }

        stage('Test') {
            steps {
                sh '''
                    . venv/bin/activate
                    pytest -v --junitxml=test-results.xml
                '''
            }
            post {
                always {
                    junit 'test-results.xml'
                }
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    rsync -av --delete \
                        --exclude 'venv' --exclude '.git' --exclude 'test-results.xml' \
                        ./ ${APP_DIR}/

                    cd ${APP_DIR}
                    [ -d venv ] || python3 -m venv venv
                    . venv/bin/activate
                    pip install -r requirements.txt

                    sudo systemctl restart ${SERVICE}
                '''
            }
        }

        stage('Health Check') {
            steps {
                sh 'curl -fsS --retry 5 --retry-delay 2 --retry-connrefused http://127.0.0.1:5000/health'
            }
        }
    }

    post {
        success { echo 'Flask app deployed successfully!' }
        failure { echo 'Pipeline failed - check the stage logs above.' }
    }
}
