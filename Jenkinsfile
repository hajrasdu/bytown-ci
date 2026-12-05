pipeline {
    agent any
    environment {
        SEED = '14'
    }
    stages {
        stage('Show the commit') {
            steps {
                sh 'git log -1 --oneline'
            }
        }
        stage('Test seed 14') {
            steps {
                sh 'python3 -m pytest -q'
            }
        }
        stage('Check the port') {
            steps {
                sh 'python3 -c "import fleet; print(fleet.mgmt_port(3))"'
            }
        }
    }
    post {
        always {
            echo "Pipeline finished for seed $SEED"
        }
    }
}
