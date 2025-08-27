pipeline {
  agent any
  stages {
    stage('Development') {
      parallel {
        stage('Development') {
          steps {
            echo 'This is Development Stage'
          }
        }

        stage('Test') {
          steps {
            echo 'This is test'
          }
        }

        stage('Plugin') {
          steps {
            echo 'This is Plugin'
          }
        }

      }
    }

    stage('QA') {
      steps {
        echo 'This is QA Stage'
      }
    }

    stage('UAT') {
      steps {
        echo 'This is UAT Stage'
      }
    }

    stage('Deployment') {
      steps {
        echo 'This is deployment stage'
      }
    }

    stage('Operate') {
      steps {
        echo 'This is operate stage'
      }
    }

  }
}