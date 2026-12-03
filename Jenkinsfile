pipeline {
    agent any

    stages {

        stage('Clonage') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/glitchhunters09/mon_projet.git'
            }
        }

        stage('Setup') {
            steps {
                sh '''
                python3 -m venv venv
                venv/bin/pip install --upgrade pip
                venv/bin/pip install -r requirements.txt
                '''
            }
        }

        stage('Tests unitaires') {
            steps {
                sh 'venv/bin/python -m pytest tests/'
            }
        }

        stage('SAST - Bandit') {
            steps {
                sh 'venv/bin/bandit -r src/ -ll'
            }
        }

        stage('Secrets Scan - Gitleaks') {
            steps {
                sh '''
                docker run --rm -v "$PWD:/repo" zricethezav/gitleaks:latest detect --source=/repo -v
                '''
            }
        }

        stage('Docker Build + Scan') {
            steps {
                sh '''
                docker build -t mon_app:latest .
                docker run --rm -v /var/run/docker.sock:/var/run/docker.sock aquasec/trivy image mon_app:latest
                '''
            }
        }

        stage('DAST - OWASP ZAP') {
            steps {
                sh '''
                venv/bin/python src/app.py &
                APP_PID=$!
                trap 'kill "$APP_PID" 2>/dev/null || true' EXIT
                sleep 5
                docker run --rm --network host -t ghcr.io/zaproxy/zaproxy:stable zap-baseline.py -t http://localhost:5000 -I
                '''
            }
        }

        stage('Clean') {
            steps {
                sh 'rm -rf venv'
            }
        }
    }

    post {
        success {
            echo "Pipeline DevSecOps réussi"
        }
        failure {
            echo "Pipeline échoué - vérifier les logs"
        }
    }
}
