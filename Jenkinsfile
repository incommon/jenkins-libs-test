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
                buildDocker(env)
                echo buildDocker(env).envDebug()
                echo buildDocker(env).config.toString()
                echo buildDocker(env).buildArgs()
            }
        }
    }
}