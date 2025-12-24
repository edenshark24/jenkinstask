pipeline {
    agent any

    stages {
        stage('Create File') {
            steps {
                echo 'Creating an empty file...'
                // 'type nul' is the Windows way to create an empty file
                bat 'type nul > empty_file.txt'
            }
        }

        stage('Print Message') {
            steps {
                // Running the echo command on Windows
                bat 'echo "Hello from Pipeline!"'
            }
        }
    }
}
