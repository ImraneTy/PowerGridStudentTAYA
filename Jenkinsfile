
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                sh 'python3 -m venv venv'
                sh './venv/bin/python -m pip install -r requirements.txt'
            }
        }

        stage('Test') {
            steps {
                sh 'rm -rf test-reports/'
                sh './venv/bin/python -m xmlrunner -o test-reports/'
            }
            post {
                always {
                    junit '**/test-reports/*.xml'
                }
            }
        }

        stage('Qualite') {
            steps {
                sh './venv/bin/python -m pip install pylint'
                sh './venv/bin/python -m pylint --exit-zero *.py > pylint.txt'
            }
            post {
                always {
                    archiveArtifacts artifacts: 'pylint.txt',
                                     allowEmptyArchive: true
                }
            }
        }
    }
}
