pipeline {
    agent any

    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {
        stage('Build') {
            steps {
                echo 'Mock build: Maven would compile and package the application.'
            }
        }
    }
}
