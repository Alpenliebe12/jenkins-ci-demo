pipeline {
    agent any

    stages {
        stage('Checkout Code') {
            steps {
                echo 'Code checked out automatically by Jenkins'
            }
        }

        stage('List Files') {
            steps {
                sh 'ls -la'
            }
        }

        stage('Create Build Directory') {
            steps {
                sh 'mkdir -p build'
            }
        }

        stage('Copy File') {
            steps {
                sh 'cp app.txt build/'
            }
        }

        stage('Display File Content') {
            steps {
                sh 'cat build/app.txt'
            }
        }
    }
}