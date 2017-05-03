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
                caution('first-pass')
                echo "${maintainer()} is cool"
                echo readCommonBash('imagename')
                buildDocker(env)
                echo buildDocker(env).envDebug()
            }
        }
    }
}