pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out source code...'
                checkout scm
            }
        }

        stage('Display index.html Content') {
            steps {
                script {
                    echo '========================================='
                    echo '        Contents of index.html          '
                    echo '========================================='
                    
                    // Read and print the file content
                    def content = readFile(file: 'index.html')
                    echo content
                    
                    echo '========================================='
                    echo '           End of index.html            '
                    echo '========================================='
                }
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed!'
        }
    }
}