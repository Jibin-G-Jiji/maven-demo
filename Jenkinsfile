pipeline{
    agent none
    tools{
        maven 'Maven'
    }
    stages{
        stage('build'){
            agent{
                label 'buildagent'
            }
            steps{
                deleteDir()
                sh '''
                    git clone https://github.com/Shibil-Basith/maven-demo.git
                    cd maven-demo
                    mvn clean package
                    ls -l
                '''
                stash name: 'project', includes: 'maven-demo/**'
            }
        }
        stage('deploy'){
            agent{
                label 'deployagent'
            }
            steps{
                deleteDir()
                unstash 'project'
                sh '''
                    cp maven-demo/target/*.war /opt/tomcat/webapps
                    ls -la /opt/tomcat/webapps
                    sudo systemctl restart tomcat
                '''
            }
        }
    }
    
}
