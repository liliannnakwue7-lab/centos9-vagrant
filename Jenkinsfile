pipeline {
    agent any

    tools {
        maven 'MAVEN3.8'
        jdk 'JDK21'
    }

    stages {
        stage('Fetch code') {
            steps {
                git branch: 'main', url: 'https://github.com/hkhcoder/vprofile-project.git'
            }
        }

        stage('Unit Test') {
            steps {
                sh 'mvn test'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn package'
            }
        }
    }
}

 stage('Unit Test') {
            steps {
                sh 'mvn test'
            }
        }

 stage('Checkstyle Analysis') {
            steps {
                sh 'mvn checkstyle:checkstyle -Dcheckstyle.failOnViolation=false'
            }
        }

        

