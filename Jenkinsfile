pipeline {
    agent {
        node {
            label 'python-alpine'
        }
    }

    stages {
        stage('Pull Repository') {
            steps {
                echo 'Pulling ....'
            }
        }
        stage('Build') {
            steps {
                echo 'Building ...'
                sleep 3
            }
        }
        
        stage('Unit Testing') {
            steps {
                echo 'Testing ...'
            }
        }
        
        stage('Security Testing') {
            steps {
                echo 'Testing Security ....'
            }
        }
        
        stage('Packaging') {
            steps {
                echo 'Packaging ...'
            }
        }
        
        stage('Push To Repository') {
            steps {
                echo 'Pushing to repository...'
            }
        }
    }
}
