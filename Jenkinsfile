pipeline{
    agent any
    tools{
        maven 'maven'
    }
    stages{
        stage('checkout'){
            steps{
                checkout scm
            }
        }
        stage('build'){
            steps{
                sh 'mvn clean package'
            }
        }
        stage('sonarqube analysis'){
            steps{
                withSonarQubeEnv('sonarqube'){
                    sh 'mvn sonar:sonar -Dsonar.projectKey=new'
                }
            }
        }
    }
}
