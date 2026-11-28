pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Getting source code from GitHub'
            }
        }

        stage('Build') {
            steps {
                echo 'Preparing website files'
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    sudo cp -r site/. /var/www/html/
                    sudo chown -R ubuntu:www-data /var/www/html/
                    sudo systemctl reload nginx
                '''
            }
        }
    }
}
