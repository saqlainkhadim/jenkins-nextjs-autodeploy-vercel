
pipeline {
    agent any

    environment {
        VERCEL_TOKEN = credentials('vercel_token')
    }

    stages {
        stage('Git Pull') {
            steps {
                bat '''
                    cd /d D:\\Work\\my-app
                    git config --global --add safe.directory D:/Work/my-app
                    git pull
                '''
            }
        }

        stage('Install') {
            steps {
                bat '''
                    cd /d D:\\Work\\my-app
                    npm install
                '''
            }
        }

        stage('Test') {
            steps {
                echo 'Skipping tests - no test script found'
            }
        }

        stage('Build') {
            steps {
                bat '''
                    cd /d D:\\Work\\my-app
                    npm run build
                '''
            }
        }

        stage('Deploy') {
            steps {
                bat '''
                    cd /d D:\\Work\\my-app
                    npx vercel --prod --yes --token=%VERCEL_TOKEN%
                '''
            }
        }
    }
}
