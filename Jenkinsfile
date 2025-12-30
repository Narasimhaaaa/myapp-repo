@Library('company-shared-lib@v1.0') _

pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                buildApp()
            }
        }
        stage('Docker Build') {
            steps {
                dockerBuild("myapp")
            }
        }
    }
}
