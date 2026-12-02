pipeline {
  agent any

  environment {
    IMAGE      = 'ak0384221/yourstore-frontend-public'
    SHA        = "${env.GIT_COMMIT.take(7)}"
    DEPLOYMENT = 'frontend'   // must match metadata.name in k8s/deployment.yaml
    CONTAINER  = 'frontend'   // must match the container name in that file
  }

  options {
    timestamps()
    disableConcurrentBuilds()
    timeout(time: 30, unit: 'MINUTES')
  }

  stages {
    stage('Install') {
      steps { sh 'npm ci' }
    }

    stage('Lint') {
      steps { sh 'npm run lint' }
    }

    stage('Test') {
      steps { sh 'npm run test' }
    }

    stage('Build Next.js') {
      steps {
        withCredentials([
          string(credentialsId: 'next-public-api-url', variable: 'NEXT_PUBLIC_API_URL'),
          string(credentialsId: 'internal-api-url',    variable: 'INTERNAL_API_URL')
        ]) {
          sh 'npm run build'
        }
      }
    }

    stage('Build & Push Image') {
      when {
        expression { env.GIT_BRANCH in ['origin/main', 'origin/staging'] }
      }
      steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                         usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
          sh '''
            BRANCH=${GIT_BRANCH#origin/}
            docker build -t $IMAGE:$SHA-k8s -t $IMAGE:$BRANCH-k8s .
            echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin
            docker push $IMAGE:$SHA-k8s
            docker push $IMAGE:$BRANCH-k8s
          '''
        }
      }
    }

    stage('Deploy to Kubernetes') {
      when { expression { env.GIT_BRANCH == 'origin/main' } }
      steps {
        withCredentials([file(credentialsId: 'kubeconfig', variable: 'KUBECONFIG')]) {
          sh '''
            kubectl apply -f k8s/
            kubectl set image deployment/$DEPLOYMENT $CONTAINER=$IMAGE:$SHA-k8s
            kubectl rollout status deployment/$DEPLOYMENT --timeout=180s
          '''
        }
      }
    }
  }

  post {
    failure {
      withCredentials([file(credentialsId: 'kubeconfig', variable: 'KUBECONFIG')]) {
        sh 'kubectl rollout undo deployment/$DEPLOYMENT || true'
      }
    }
    always {
      sh 'docker logout || true'
    }
  }
}