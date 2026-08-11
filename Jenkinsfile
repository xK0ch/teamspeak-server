pipeline {
  agent any

  options {
    disableConcurrentBuilds()
    timestamps()
    buildDiscarder(logRotator(numToKeepStr: '20'))
  }

  triggers {
    cron('H 4 * * *')
  }

  environment {
    HOST_USER = credentials('TEAMSPEAK_HOST_USER')
    TS_QUERY_ADMIN_PASSWORD = credentials('TEAMSPEAK_QUERY_ADMIN_PASSWORD')
  }

  stages {
    stage('Deploy') {
      steps {
        sh 'docker compose -f docker-compose-teamspeak-server.yml pull'
        sh 'docker compose -f docker-compose-teamspeak-server.yml up -d --force-recreate'
      }
    }
  }

  post {
    always {
      sh 'docker image prune -f'
    }
  }
}
