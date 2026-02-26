pipeline {
    agent any
    environment {
        KUBECONFIG = '/home/mamatha/.kube/config'
    }

    stages {
        stage('deploy') {
            steps {
                sh 'kubectl apply -f /home/mamatha/docker/deployment.yaml'
                sh 'kubectl apply -f /home/mamatha/docker/hpa.yaml '
                sh 'kubectl apply -f /home/mamatha/docker/svc.yaml '
            }
        }
    }
}
