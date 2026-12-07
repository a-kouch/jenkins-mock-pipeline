pipeline {
    agent any

    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {
        stage('Build') {
            steps {
                echo 'Use Maven to compile the Java source code and package the application as a JAR.'
            }
        }

        stage('Unit and Integration Tests') {
            steps {
                echo 'Use JUnit to test individual components and Maven Failsafe to run tests that verify components work together.'
            }
        }

        stage('Code Analysis') {
            steps {
                echo 'Use SonarQube to analyse the source code for bugs and maintainability issues.'
            }
        }

        stage('Security Scan') {
            steps {
                echo 'Use OWASP Dependency-Check to scan third-party dependencies for known vulnerabilities.'
            }
        }

        stage('Deploy to Staging') {
            steps {
                echo 'Use AWS CodeDeploy to deploy the packaged application to a staging EC2 instance.'
            }
        }

        stage('Integration Tests on Staging') {
            steps {
                echo 'Use REST Assured to verify that API endpoints and their dependent services work together in staging.'
            }
        }

        stage('Deploy to Production') {
            steps {
                echo 'Use AWS CodeDeploy to deploy the validated application package to a production EC2 instance.'
            }
        }
    }
}
