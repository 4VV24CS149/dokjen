
pipeline {
    agent any

    environment {
        DOCKER_PATH = 'C:\\Users\\STUDENT\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe'
        IMAGE_NAME = 'localhost:5000/demo_app'
    }

    stages {

        stage('1. Checkout Code') {
            steps {
                echo 'Checking out source code...'
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                echo 'Compiling Python application...'

                bat '''
                    "C:\\Users\\STUDENT\\AppData\\Local\\Programs\\Python\\Python313\\python.exe" -m py_compile app.py
                '''

                echo 'Python compilation successful!'
            }
        }

        stage('3. Check Docker') {
            steps {
                echo 'Checking Docker installation...'

                bat '''
                    "C:\\Users\\STUDENT\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" --version
                '''
            }
        }

        stage('4. Build & Tag Docker Image') {
            steps {
                echo 'Building Docker image...'

                bat '''
                    "C:\\Users\\STUDENT\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" build -t localhost:5000/demo_app:%BUILD_NUMBER% -t localhost:5000/demo_app:latest .
                '''
            }
        }

        stage('5. Verify Docker Image') {
            steps {
                echo 'Listing Docker images...'

                bat '''
                    "C:\\Users\\STUDENT\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" images
                '''
            }
        }

    }

    post {
        success {
            echo 'SUCCESS: Jenkins pipeline completed successfully!'
        }

        failure {
            echo 'FAILURE: Jenkins pipeline failed. Check Console Output.'
        }

        always {
            echo 'Jenkins pipeline execution finished.'
        }
    }
}
