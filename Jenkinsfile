pipeline {
  agent any
  stages {
    stage('checkout') {
      steps {
        git(url: 'https://github.com/oxgoodatta/jenkins-demo', branch: 'main')
      }
    }

  }
  environment {
    build = ''
  }
}