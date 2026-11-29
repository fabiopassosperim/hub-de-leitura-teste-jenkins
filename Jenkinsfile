

pipeline {
    agent any

    tools {
        nodejs 'nodejs'
    }

    stages {
        stage('Baixar aplicação') {
            steps {
                dir('app') {
                    git branch: 'main',
                        url: 'https://github.com/fabiopassosperim/hub-de-leitura-integrado.git'
                }
            }
        }

        stage('Instalar dependências') {
            steps {
                dir('app') {
                    sh 'npm install'
                }

                sh 'npm install'
            }
        }

        stage('Preparar banco de dados') {
            steps {
                dir('app') {
                    sh 'npm run db'
                }
            }
        }

        stage('Iniciar aplicação') {
            steps {
                dir('app') {
                    sh 'nohup npm start > app.log 2>&1 & echo $! > app.pid'
                }

                sh '''
                    for i in $(seq 1 60); do
                        if curl -fsS http://localhost:3000/api/health > /dev/null; then
                            echo "Aplicação disponível!"
                            exit 0
                        fi
                        sleep 2
                    done

                    echo "A aplicação não iniciou."
                    cat app/app.log
                    exit 1
                '''
            }
        }

        stage('Executar testes Cypress') {
            steps {
                sh 'CYPRESS_VERIFY_TIMEOUT=60000 npm test'
            }
        }
    }

    post {
        always {
            sh '''
                if [ -f app/app.pid ]; then
                    kill $(cat app/app.pid) 2>/dev/null || true
                fi
            '''
        }
    }
}

