
pipeline {
    agent {
        label 'docker-agent'
    }

    stages {

        stage('Check all Nodes') {
            steps {
                sh 'kubectl get nodes'
            }
        }

        stage('Deploying YAML') {
            steps {
                sh 'kubectl apply -f multistage-deployment.yaml'
            }
        }

        stage('Verify Deployment') {
            steps {
                sh 'kubectl rollout status deployment/multistage-deployment'
            }
        }

        stage('List Generated Pods') {
            steps {
                sh 'kubectl get pods -o wide'
            }
        }
    }
}
