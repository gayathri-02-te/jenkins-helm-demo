pipeline {
    agent any

    stages {

        stage('Check Kubernetes') {
            steps {
                sh 'kubectl get nodes'
            }
        }

        stage('Check Helm') {
            steps {
                sh 'helm version'
            }
        }

        stage('Deploy Application') {
            steps {
                sh '''
                helm upgrade --install nginx ./nginx-chart
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                kubectl get pods
                kubectl get svc
                '''
            }
        }
    }
}
