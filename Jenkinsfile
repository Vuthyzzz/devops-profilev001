pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/Vuthyzzz/devops-profilev001.git'
            }
        }

        stage('Build') {
            steps {
                sh 'docker build -t devops-profile .'
            }
        }

        stage('Deploy') {
            steps {
                sh 'docker run -d -p 8080:80 devops-profile'
            }
        }
    }
}