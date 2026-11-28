
pipeline {
    agent any

    tools {
        nodejs 'nodejs'
    }

    stages {
        stage('Instalação das dependencias') {
            steps {
                sh 'npm install'
            }
        }

        stage('Execução dos testes') {
            steps {
                sh 'CYPRESS_VERIFY_TIMEOUT=60000 npm test'
            }
        }
    }
}

