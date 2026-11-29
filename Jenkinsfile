pipeline {
  agent any
  options {
    disableConcurrentBuilds()
    timeout(time: 40, unit: 'MINUTES')
  }
  environment {
    AWS_REGION = 'us-east-1'
    REGISTRY   = '680406775361.dkr.ecr.us-east-1.amazonaws.com'
    CLUSTER    = 'MED-PHARM'
    NAMESPACE  = 'med-erp'
  }
  stages {
    stage('Checkout') {
      steps {
        checkout scm
        script {
          env.TAG = sh(script: 'git rev-parse --short=8 HEAD', returnStdout: true).trim()
        }
        echo "Building tag ${env.TAG}"
      }
    }

    stage('Build & Push Images') {
      steps {
        sh 'aws ecr get-login-password --region $AWS_REGION | docker login --username AWS --password-stdin $REGISTRY'
        sh '''
          for s in user-service product-service order-service; do
            docker build -t $REGISTRY/med-erp/$s:$TAG $s/
            docker push $REGISTRY/med-erp/$s:$TAG
          done
        '''
      }
    }

    stage('Deploy to EKS') {
      steps {
        sh 'aws eks update-kubeconfig --name $CLUSTER --region $AWS_REGION'
        sh '''
          kubectl apply -f k8s/configmaps/ -f k8s/services/ -f k8s/hpa/
          for s in user-service product-service order-service; do
            sed "s|med-erp/$s:v1|med-erp/$s:$TAG|" k8s/deployments/$s-deployment.yaml | kubectl apply -f -
          done
          for s in user-service product-service order-service; do
            kubectl -n $NAMESPACE rollout status deployment/$s --timeout=300s
          done
        '''
      }
    }

    stage('Verify') {
      steps {
        sh 'kubectl -n $NAMESPACE get pods'
      }
    }
  }
  post {
    always  { sh 'docker image prune -af || true' }
    success { echo "Deployed tag ${env.TAG}" }
    failure { echo 'Pipeline failed. Check the stage logs above.' }
  }
}
