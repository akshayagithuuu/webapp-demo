pipeline {
    agent any

    triggers {
        pollSCM('* * * * *')
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Build / Validate') {
            steps {
                bat 'if not exist index.html exit /b 1'
                echo 'Build validation passed'
            }
        }
        stage('Deploy') {
            steps {
                bat '''
                robocopy "%WORKSPACE%" "C:\\webdeploy-pipeline" /MIR /XD .git /XF Jenkinsfile
                if %ERRORLEVEL% LSS 8 exit /b 0
                '''
            }
        }
    }

    post {
        success { echo 'Deployment successful' }
        failure { echo 'Deployment failed' }
    }
}
