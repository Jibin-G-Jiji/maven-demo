pipeline {
    agent none
    tools {
        maven 'Maven'
    }
    stages {
        stage('build') {
            agent {
                label 'buildagent'
            }
            steps {
                deleteDir()
                sh '''
                    git clone https://github.com/Shibil-Basith/maven-demo.git
                    cd maven-demo
                    mvn clean package
                    ls -l
                '''
            }
        }
    }
}
