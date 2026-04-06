pipeline {
    agent any

    stages {
        stage('Clone Code') {
            steps {
                git branch: "${env.BRANCH_NAME}", url: 'https://github.com/your-repo.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t myapp:${env.BRANCH_NAME} .'
            }
        }

        stage('Run Container') {
            steps {
                sh 'docker run -d -p 80:80 myapp:${env.BRANCH_NAME}'
            }
        }
    }
}
