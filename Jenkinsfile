pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/YOUR_USERNAME/devops-portfolio.git'
            }
        }

        stage('Build') {
            steps {
                sh 'docker build -t devops-portfolio .'
            }
        }

        stage('Deploy') {
            steps {
                sh 'docker run -d -p 8080:80 devops-portfolio'
            }
        }
    }
}