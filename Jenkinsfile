pipeline {
    agent any

    stages {

        stage('Clone repository') {
            steps {
                git url: 'https://github.com/<your-username>/nginx-jenkins-pipeline.git', branch: 'main'
            }
        }

        stage('Build image') {
            steps {
                sh 'docker build -t <dockerhub-username>/nginx-demo:latest .'
            }
        }

        stage('Push image') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'USER',
                    passwordVariable: 'PASS'
                )]) {
                    sh '''
                        echo $PASS | docker login -u $USER --password-stdin
                        docker push <dockerhub-username>/nginx-demo:latest
                    '''
                }
            }
        }
    }
}