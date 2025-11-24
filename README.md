# test


docker build -t name .
docker run -d -p 8080:8080 <image>



pipeline {
    agent any

    environment {
        DEPLOY_PATH = "/var/www/myhtmlapp"   // change to your server folder
    }

    stages {

        stage('Checkout') {
            steps {
                git url: 'https://github.com/your/repo.git', branch: 'main'
            }
        }

        stage('Deploy to File System') {
            steps {
                // Create folder if it doesn't exist
                sh 'mkdir -p $DEPLOY_PATH'

                // Clear old deployment files
                sh 'rm -rf $DEPLOY_PATH/*'

                // Copy all static files (HTML, CSS, JS, images)
                sh 'cp -r * $DEPLOY_PATH/'
            }
        }
    }

    post {
        success {
            echo "Static website deployed successfully!"
        }
        failure {
            echo "Deployment failed."
        }
    }
}
