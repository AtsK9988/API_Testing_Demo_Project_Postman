pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install Newman') {
            steps {
                bat 'npm install newman newman-reporter-htmlextra --no-audit --no-fund'
            }
        }

        stage('Run API Tests') {
            steps {
                bat '''
                if not exist newman-reports mkdir newman-reports
                npx newman run postman\\Restful-Booker.postman_collection.json ^
                  -e postman\\Restful-Booker-QA.postman_environment.json ^
                  --delay-request 300 ^
                  -r cli,junit,htmlextra ^
                  --reporter-junit-export newman-reports\\results.xml ^
                  --reporter-htmlextra-export newman-reports\\report.html
                '''
            }
        }
    }

    post {
        always {
            junit allowEmptyResults: true, testResults: 'newman-reports/results.xml'
            archiveArtifacts artifacts: 'newman-reports/*', allowEmptyArchive: true
        }
    }
}