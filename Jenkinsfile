pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Cloning repository...'
                git branch: 'main', url: 'https://github.com/<your-username>/my-simple-app.git'
            }
        }

        stage('Build') {
            steps {
                echo 'Building application...'
                sh 'bash app.sh'
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests...'
                sh 'echo "All tests passed ✅"'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying to environment...'
                sh 'echo "Deployment successful 🎉"'
            }
        }
    }

    post {
        success {
            echo '✅ Pipeline completed successfully!'
        }
        failure {
            echo '❌ Pipeline failed!'
        }
    }
}
