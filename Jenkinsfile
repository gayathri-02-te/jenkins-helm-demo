pipeline {
    agent any

    environment {
        KUBECONFIG = '/var/jenkins_home/k3s.yaml'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Verify Cluster') {
            steps {
                sh 'kubectl get nodes'
            }
        }

        stage('Deploy') {
            steps {
                sh 'helm upgrade --install nginx ./nginx-chart'
            }
        }

        stage('Verify Deployment') {
            steps {
                sh 'kubectl get pods'
                sh 'helm list'
            }
        }
    }
}
