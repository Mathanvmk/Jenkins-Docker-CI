
pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5001"
        IMAGE_NAME = "ved-app"

        PYTHON = "C:\\Users\\matha\\AppData\\Local\\Programs\\Python\\Python313\\python.exe"

        DOCKER = "C:\\Program Files\\Docker\\Docker\\resources\\bin\\docker.exe"
    }

    stages {

        stage('1. Application Build & Test') {
            steps {
                bat '"%PYTHON%" --version'
                bat '"%PYTHON%" app.py'
            }
        }

        stage('2. Build & Tag Docker Image') {
            steps {
                bat '"%DOCKER%" --version'

                bat '"%DOCKER%" build -t %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER% -t %REGISTRY%/%IMAGE_NAME%:latest .'
            }
        }

        stage('3. Push Image to Registry') {
            steps {
                bat '"%DOCKER%" push %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER%'

                bat '"%DOCKER%" push %REGISTRY%/%IMAGE_NAME%:latest'
            }
        }
    }

    post {
        success {
            echo 'Pipeline succeeded!'
        }

        failure {
            echo 'Pipeline failed! Check the console output.'
        }
    }
}
