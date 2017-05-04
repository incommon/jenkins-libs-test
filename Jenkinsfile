pipeline {
    agent { label 'docker' }

    stages {
        stage('Build') { 
            steps { 
                echo 'make' 
            }
        }
        stage('Test'){
            steps {
                echo 'make check'
                echo 'reports/**/*.xml' 
            }
        }
        stage('Deploy') {
            steps {
                echo 'make publish'
            }
        }
        stage('Test lib'){
            steps {
                script {
                  def build = buildDocker(env)
                  echo build.envDebug()
                  echo build.config.toString()
                  def cfgCopy = build.config.clone
                  echo cfgCopy.remove("maintainer").toString()
                  echo cfgCopy.toString()
                  echo build.buildArgs()
                }
            }
        }
    }
}