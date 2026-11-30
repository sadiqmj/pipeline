pipeline {
    agent {
        node {
            label 'python-alpine'
        }
    }

    stages {
        stage('Pull Repository') {
            steps {
                git branch: 'main',
                url: 'https://github.com/sadiqmj/billing.git',
                credentialsId: 'github-access-token'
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
