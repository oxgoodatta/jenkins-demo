pipeline {
  agent any
  stages {
    stage('checkout') {
      steps {
        git(url: 'https://github.com/oxgoodatta/jenkins-demo', branch: 'main')
      }
    }

    stage('listing') {
      steps {
        sh 'ls -la'
      }
    }

  }
  environment {
    build = ''
  }
}